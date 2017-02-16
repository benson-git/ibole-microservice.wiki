# **iBole-microservice架构设计文档**


## 微服务框架设计

### RPC框架选型和封装
---
  基于gRPC的以下几大特性，选择gRPC作为微服务框架的RPC实现.
- 高性能、通用的开源RPC框架
- 由Google主要面向移动应用开发
- 基于ProtoBuf(Protocol Buffers)序列化协议开发，且支持众多开发语言
- 基于HTTP/2标准设计，带来诸如双向流控、头部压缩、单TCP连接上的多路复用请求等特性
- 相比其他RPC框架，其在移动设备上表现更好，更省电和节省空间占用

gRPC-java library设计作为服务端与其他语言的客户端之间通过网络传输经过ProtoBuf序列化协议处理后的数据实现通信。基本的开发步骤：

  1）需要使用protobuf定义接口（gRPC IDL - rpc服务接口定义语言），即.proto文件

  2）然后使用compile工具生成特定语言的执行代码，比如JAVA、C/C++、Python等。类似于thrift，为了解决跨语言问题。

  3）启动一个Server端，server端通过侦听指定的port，来等待Client链接请求，通常使用Netty来构建，gRPC内置了Netty的支持。

  4）启动一个或者多个Client端，Client也是基于Netty，Client通过与Server建立TCP长链接，并发送请求；Request与Response均被封装成HTTP2的stream Frame，通过Netty Channel进行交互。

![支持多语言客户端通信](https://github.com/benson-git/wiki-docs/blob/master/images/grpc%20server.png)
  

### 服务注册和发现设计
---
![Service discovery](https://github.com/benson-git/wiki-docs/blob/master/images/server%20discovery.png)


