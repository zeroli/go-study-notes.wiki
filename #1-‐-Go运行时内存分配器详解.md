## 一、整体设计思想

Go的内存分配器基于**TCMalloc**（Thread-Caching Malloc）设计，主要目标是：
- **高性能**：减少锁竞争，支持高并发
- **低碎片率**：通过size class和span管理减少内存碎片
- **可扩展性**：适应从小对象到大对象的各种分配需求

## 二、核心数据结构

### 1. **三级缓存架构**

```
mcache (P级缓存，无锁)
   ↓
mcentral (全局缓存，有锁)
   ↓
mheap (堆内存管理器)
```

### 2. **关键组件**

**mspan（内存跨度）**
- 基本管理单位，由连续的page（8KB）组成
- 每个mspan只分配特定大小的对象（size class）
- 包含：startAddr、npages、nelems、allocBits等

**mcache（P本地缓存）**
- 每个P（逻辑处理器）拥有一个mcache
- 包含所有size class的mspan（共68个）
- 无锁访问，极快的分配速度

**mcentral（中心缓存）**
- 全局共享，按size class组织
- 维护两个链表：有空闲对象的mspan和已满的mspan
- 需要加锁访问

**mheap（堆管理器）**
- 管理所有的mspan
- 从OS申请内存（通过arena）
- 维护空闲mspan的树状结构（radix tree）

## 三、内存分配策略

### **按大小分级**

1. **微小对象（Tiny）**：< 16B且无指针
   - 多个对象合并分配到一个16B块中
   - 使用mcache.tiny缓冲区
   - 减少内存浪费

2. **小对象（Small）**：16B - 32KB
   - 使用size class机制（68个级别）
   - 从mcache的对应mspan分配
   - 例如：17B对象分配到32B的span中

3. **大对象（Large）**：> 32KB
   - 直接从mheap分配
   - 按页对齐分配，不走mcache

### **Size Class表**

```
class  bytes/obj  objects/span  waste
    1          8           1024    0.88%
    2         16            512    0.78%
    3         32            256    1.56%
    ...
   67      28672              1   12.50%
   68      32768              1    0.00%
```

## 四、分配流程

### **小对象分配流程**

```go
// 伪代码
func mallocgc(size uintptr, typ *_type) unsafe.Pointer {
    // 1. 计算size class
    sizeclass := size_to_class(size)
    
    // 2. 从mcache获取对应的mspan
    span := c.alloc[sizeclass]
    
    // 3. 从mspan分配对象
    v := nextFreeFast(span)
    if v == 0 {
        v = nextFreeSlow(span)  // 需要填充mspan
    }
    
    // 4. 标记已分配（更新allocBits）
    markAllocated(span, v)
    
    return unsafe.Pointer(v)
}
```

### **mspan填充流程**

当mcache中的mspan无空闲对象时：

1. **从mcentral获取**
   ```go
   c.refill(sizeclass)
   mcentral[sizeclass].cacheSpan()
   ```

2. **mcentral扩容**
   - 如果mcentral也无空闲span
   - 从mheap申请新的mspan
   - 根据size class计算需要的页数

3. **mheap分配**
   - 在页堆中查找足够大的空闲span
   - 使用radix tree加速查找
   - 可能需要向OS申请新内存（mmap）

## 五、关键实现细节

### 1. **Bitmap管理**

**allocBits（分配位图）**
```
每个mspan维护allocBits，1表示已分配，0表示空闲
通过位运算快速查找空闲slot
```

**gcBits（GC标记位图）**
```
用于垃圾回收标记对象
与allocBits配合实现sweep清理
```

### 2. **Arena内存布局**

```
[heap arena] <- 64MB对齐的连续内存区域
    ├── spans table (mspan指针映射)
    ├── bitmap (GC标记位图)
    └── arena data (实际对象数据)
```

### 3. **无锁优化**

- **P本地缓存**：每个P独享mcache，避免锁竞争
- **CAS操作**：在某些情况下使用原子操作替代锁
- **批量操作**：一次性分配/释放多个对象

### 4. **内存回收机制**

**Span回收**
```go
// span空闲时归还
func (c *mcache) releaseAll() {
    for i := range c.alloc {
        s := c.alloc[i]
        if s != &emptymspan {
            mcentral[i].uncacheSpan(s)
        }
    }
}
```

**与GC的配合**
- Sweep阶段清理已标记为垃圾的对象
- 更新mspan的allocCount
- 将空闲span归还给mcentral/mheap

## 六、性能优化技术

### 1. **预分配与批量分配**
- mcentral一次给mcache分配整个span
- 减少锁获取频率

### 2. **内存对齐**
- 所有分配按size class对齐
- 利用CPU缓存行（cache line）

### 3. **NUMA感知**（Go 1.14+）
- 在NUMA架构上优化内存分配局部性

### 4. **自适应调整**
- 根据实际使用情况调整span大小
- 动态平衡内存利用率和性能

## 七、相关源码文件

- `runtime/malloc.go` - 主要分配逻辑
- `runtime/mheap.go` - 堆管理器实现
- `runtime/mcentral.go` - 中心缓存实现
- `runtime/mcache.go` - P本地缓存实现
- `runtime/mspan.go` - span数据结构
- `runtime/sizeclasses.go` - size class定义

## 八、总结

Go内存分配器的核心优势：

1. **分层设计**：mcache→mcentral→mheap三级缓存最大化性能
2. **无锁快路径**：P本地分配避免锁竞争
3. **灵活分级**：通过size class适配不同大小的对象
4. **低碎片**：span机制和预分配策略减少内存碎片
5. **与GC集成**：通过bitmap和sweep机制高效回收内存

这种设计使得Go在高并发场景下仍能保持出色的内存分配性能。