# Architecture

## Storage
- Key-Value Engine: Rocks DB
- Failure tolerance: Raft
    + The original version has poor performance, so there is [optimization of Raft](https://zhuanlan.zhihu.com/p/25735592)
- Region
    + Divide the key into multiple Region, the keys in one region is continuous, and limit that the maximum size of the data that reside in one region (by default is 64mb)
    + Distribute the regions among the nodes, and keep the number of regions in each node balanced.
    + Region has replica, which will be stored in different nodes. One of them will be elected as leader, others will be follower. All read/write request is processed by leader, and leader send to all followers.
    ![image](https://user-images.githubusercontent.com/11788053/90328528-dd844680-df51-11ea-8f33-dfecd59160b7.png)
- MVCC
    + 很多数据库都会实现多版本控制（MVCC），TiKV 也不例外。设想这样的场景，两个 Client 同时去修改一个 Key 的 Value，如果没有 MVCC，就需要对数据上锁，在分布式场景下，可能会带来性能以及死锁问题。
    + Example of the arrangement of key
    ```
	Key1-Version3 -> Value
	Key1-Version2 -> Value
	Key1-Version1 -> Value
	……
	Key2-Version4 -> Value
	Key2-Version3 -> Value
	Key2-Version2 -> Value
	Key2-Version1 -> Value
	……
	KeyN-Version2 -> Value
	KeyN-Version1 -> Value
	……
    ```
- Transaction
    + [percolator](https://www.usenix.org/legacy/event/osdi10/tech/full_papers/Peng.pdf)
    + TiKV 的事务采用乐观锁，事务的执行过程中，不会检测写写冲突，只有在提交过程中，才会做冲突检测，冲突的双方中比较早完成提交的会写入成功，另一方会尝试重新执行整个事务。当业务的写入冲突不严重的情况下，这种模型性能会很好，比如随机更新表中某一行的数据，并且表很大。但是如果业务的写入冲突严重，性能就会很差，举一个极端的例子，就是计数器，多个客户端同时修改少量行，导致冲突严重的，造成大量的无效重试。