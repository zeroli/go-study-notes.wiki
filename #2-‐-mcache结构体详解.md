# mcache结构体详解

## 一、mcache结构体定义

```go
// runtime/mcache.go
type mcache struct {
    // 1. 微小对象分配器
    tiny             uintptr  // 当前tiny块的起始地址
    tinyoffset       uintptr  // tiny块中的当前偏移
    tinyAllocs       uintptr  // 微小对象分配计数
    
    // 2. 核心：mspan数组（按size class索引）
    alloc [numSpanClasses]*mspan  // numSpanClasses = 136 (68*2)
    
    // 3. 栈缓存
    stackcache [_NumStackOrders]stackfreelist
    
    // 4. 性能统计
    local_scan       uintptr  // 扫描的字节数
    local_tinyallocs uintptr  // tiny分配计数
    local_largefree  uintptr  // 大对象释放的字节数
    local_nlargefree uintptr  // 大对象释放计数
    local_nsmallfree [_NumSizeClasses]uintptr  // 小对象释放计数
    
    // 5. 刷新标志
    flushGen uint32
}
```

## 二、关键字段详解

### 1. **alloc数组 - 核心管理结构**

```go
alloc [136]*mspan
```

**为什么是136个？**
- Go有68个size class（对象大小级别）
- 每个size class有2种类型：
  - **scan类型**：包含指针，需要GC扫描
  - **noscan类型**：不含指针，无需GC扫描
- 136 = 68 × 2

**索引计算方式：**
```go
// 根据size class和是否包含指针计算索引
func makeSpanClass(sizeclass uint8, noscan bool) spanClass {
    if noscan {
        return spanClass(sizeclass<<1 | 1)  // 奇数索引
    }
    return spanClass(sizeclass << 1)         // 偶数索引
}

// 示例：
// sizeclass=1, scan   -> index=2  (1<<1 = 2)
// sizeclass=1, noscan -> index=3  (1<<1 | 1 = 3)
// sizeclass=2, scan   -> index=4
// sizeclass=2, noscan -> index=5
```

### 2. **tiny分配器 - 微小对象优化**

```go
tiny       uintptr  // 指向当前16B块
tinyoffset uintptr  // 当前块内的偏移量（0-16）
```

**工作原理：**
```go
// 分配微小对象（<16B，无指针）
func mallocTiny(size uintptr) unsafe.Pointer {
    off := c.tinyoffset
    
    // 对齐
    if size&7 == 0 {
        off = alignUp(off, 8)
    } else if size&3 == 0 {
        off = alignUp(off, 4)
    } else if size&1 == 0 {
        off = alignUp(off, 2)
    }
    
    // 检查是否有足够空间
    if off+size <= maxTinySize {
        // 从当前tiny块分配
        x := unsafe.Pointer(c.tiny + off)
        c.tinyoffset = off + size
        return x
    }
    
    // 当前块不够，分配新的16B块
    span := c.alloc[tinySpanClass]
    v := nextFreeFast(span)
    c.tiny = v
    c.tinyoffset = size
    return unsafe.Pointer(v)
}
```

**优势：**
- 减少内存浪费：多个小对象共享16B块
- 提高缓存效率：相关小对象紧凑存储

### 3. **stackcache - 栈缓存**

```go
stackcache [4]stackfreelist

// 对应不同大小的栈：
// _StackMin = 2048    (2KB)
// 4KB, 8KB, 16KB
```

用于快速分配和释放goroutine栈，避免频繁访问全局栈池。

## 三、mcache如何管理mspan

### 1. **初始化流程**

```go
// 分配新的mcache
func allocmcache() *mcache {
    // 从固定大小的mcache池分配
    c := (*mcache)(mheap_.cachealloc.alloc())
    
    // 初始化所有span为空
    for i := range c.alloc {
        c.alloc[i] = &emptymspan
    }
    
    // 重置tiny分配器
    c.tiny = 0
    c.tinyoffset = 0
    
    return c
}
```

### 2. **mspan获取机制**

```go
// 从mcache获取对象
func (c *mcache) nextFree(spc spanClass) (v gclinkptr, s *mspan) {
    // 1. 获取对应的mspan
    s = c.alloc[spc]
    
    // 2. 尝试快速分配
    freeIndex := s.nextFreeIndex()
    if freeIndex == s.nelems {
        // span已满，需要重新填充
        c.refill(spc)
        s = c.alloc[spc]
        freeIndex = s.nextFreeIndex()
    }
    
    // 3. 计算对象地址
    v = gclinkptr(freeIndex*s.elemsize + s.base())
    s.allocCount++
    
    return
}
```

### 3. **mspan填充（refill）**

```go
// 当前span用完时，从mcentral获取新span
func (c *mcache) refill(spc spanClass) {
    // 1. 获取当前span
    s := c.alloc[spc]
    
    // 2. 如果当前span非空，归还给mcentral
    if s != &emptymspan {
        // 将已满的span还回去
        mheap_.central[spc].mcentral.uncacheSpan(s)
    }
    
    // 3. 从mcentral获取有空闲对象的span
    s = mheap_.central[spc].mcentral.cacheSpan()
    if s == nil {
        throw("out of memory")
    }
    
    // 4. 更新mcache
    c.alloc[spc] = s
}
```

### 4. **span分配示意图**

```
mcache.alloc数组结构：
┌─────────────────────────────────────────┐
│ Index  SizeClass  Type    mspan Pointer │
├─────────────────────────────────────────┤
│  0        0       scan    &emptymspan   │  (特殊值)
│  1        0       noscan  &emptymspan   │
│  2        1(8B)   scan    mspan@0x...   │ ──┐
│  3        1(8B)   noscan  mspan@0x...   │   │
│  4        2(16B)  scan    mspan@0x...   │   │
│  5        2(16B)  noscan  mspan@0x...   │   │ 136个指针
│  ...                                    │   │
│  134      67      scan    mspan@0x...   │   │
│  135      67      noscan  mspan@0x...   │ ──┘
└─────────────────────────────────────────┘

每个mspan指向的结构：
mspan {
    startAddr: 0x...        // 起始地址
    npages: 1               // 页数
    nelems: 1024            // 对象数量
    allocCount: 328         // 已分配数量
    allocBits: [bitmap...]  // 分配位图
    elemsize: 8             // 对象大小
}
```

## 四、分配路径详解

### **完整分配流程**

```go
// 1. 入口函数
func mallocgc(size uintptr, typ *_type, needzero bool) unsafe.Pointer {
    // 获取当前P的mcache
    c := gomcache()
    
    // 2. 微小对象路径 (<16B, 无指针)
    if size <= maxSmallSize-mallocHeaderSize {
        if !typ.ptrdata && size < maxTinySize {
            return mallocTiny(c, size)
        }
        
        // 3. 小对象路径 (16B - 32KB)
        sizeclass := size_to_class8(size)
        spc := makeSpanClass(sizeclass, noscan)
        span := c.alloc[spc]
        v := nextFreeFast(span)
        if v == 0 {
            v, span = c.nextFree(spc)  // 可能触发refill
        }
        return v
    }
    
    // 4. 大对象路径 (>32KB)
    span := mheap_.allocLarge(size, noscan)
    return span.base()
}
```

### **快速路径优化**

```go
// 无分支的快速分配
func nextFreeFast(s *mspan) gclinkptr {
    // 使用位图快速查找空闲slot
    theBit := sys.Ctz64(s.allocCache)  // Count Trailing Zeros
    if theBit < 64 {
        result := s.freeindex + uintptr(theBit)
        if result < s.nelems {
            s.allocCache >>= (theBit + 1)
            s.freeindex = result + 1
            s.allocCount++
            return gclinkptr(result*s.elemsize + s.base())
        }
    }
    return 0
}
```

## 五、释放与回收

### 1. **span归还流程**

```go
// 释放mcache时归还所有span
func (c *mcache) releaseAll() {
    for i := range c.alloc {
        s := c.alloc[i]
        if s != &emptymspan {
            // 归还给mcentral
            mheap_.central[i].mcentral.uncacheSpan(s)
            c.alloc[i] = &emptymspan
        }
    }
}
```

### 2. **P切换时的处理**

```go
// 当M从P分离时
func procresize(nprocs int32) {
    // ...
    for i := oldprocs; i < nprocs; i++ {
        pp := allp[i]
        pp.mcache = allocmcache()  // 分配新mcache
    }
    
    for i := nprocs; i < oldprocs; i++ {
        pp := allp[i]
        pp.mcache.releaseAll()     // 释放旧mcache
        freemcache(pp.mcache)
    }
}
```

## 六、性能特性

### **优势：**

1. **无锁访问**
   - 每个P独享一个mcache
   - 分配操作完全无锁

2. **缓存友好**
   - 按size class组织，减少碎片
   - 热点数据聚集在mcache中

3. **快速路径**
   - nextFreeFast使用位操作，极快
   - CPU缓存命中率高

4. **类型分离**
   - scan/noscan分开管理
   - GC只需扫描scan类型

### **内存开销：**

```go
sizeof(mcache) ≈ 136 * 8 bytes (指针数组)
                + 栈缓存 + 统计字段
                ≈ 1.5 KB / P
```

对于128个P的系统，总开销约192KB，完全可接受。

## 七、总结

mcache的设计精髓在于：

1. **分层缓存**：作为三级缓存的第一层，提供最快访问
2. **类型细分**：136个槽位精确匹配不同需求
3. **无锁设计**：P本地访问避免竞争
4. **智能优化**：tiny分配器、快速路径等多重优化
5. **协同工作**：与mcentral、mheap、GC紧密配合

这种设计使Go在高并发场景下能够保持极高的内存分配性能。