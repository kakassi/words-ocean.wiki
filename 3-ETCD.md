etcd is a distributed reliable key-value store for the most critical data of a distributed system, with a focus on being:

Simple: well-defined, user-facing API (gRPC)
Secure: automatic TLS with optional client cert authentication
Fast: benchmarked 10,000 writes/sec
Reliable: properly distributed using Raft


1 etc的来源: 了 et cetera

  etcd 的来源了 et cetera distributed

2 raft算法

3 ...

etcd是分布式系统中最关键数据的分布式可靠键值存储，重点是：
简单：定义明确、面向用户的API（gRPC）
安全：自动TLS，可选客户端证书身份验证
快速：以每秒10000次写入为基准
可靠：使用Raft正确分布

TLS = Transport Layer Security 中文意思：传输层安全协议
它是 SSL（Secure Sockets Layer） 的继任者，更安全、更现代。

TLS 用于 在网络上传输数据时保证安全性，主要功能有三个：

加密（Encryption）

所有数据在网络中都是加密的，即使被截获，也无法被直接读取。

举例：在 ETCD 中，客户端和服务端通过 TLS 通信，防止配置数据被窃听。

认证（Authentication）

可以确认对方的身份是否可信。

在 ETCD 中，你可以启用 客户端证书身份验证（client cert authentication），确保只有授权客户端才能访问数据。

完整性（Integrity）

数据在传输过程中不会被篡改，接收方可以验证数据是否被修改过。


在 ETCD 的文档中说：

“Secure: automatic TLS with optional client cert authentication”


---

etcd is written in Go and uses the [Raft](https://raft.github.io/) consensus algorithm to manage a highly-available replicated log.



------------------------
