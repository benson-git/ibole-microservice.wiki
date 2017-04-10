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
服务注册和发现采用客户端负载均衡方案。服务端实例注册自己的地址到注册中心，客户端从注册中心订阅服务提供者的地址，获取地址后，根据负载均衡实现策略进行服务路由。该负载均衡方案的负载能力和客户端进程在一起，和客户端的生命周期一致，如果负载均衡进程down了，则客户端也down了，而且只影响本身客户端，不会影响其他客户端。

服务注册和发现组件使用zookeeper作为解决方案。它有如下优点：
 1. Curator是Netflix公司开源的一个Zookeeper客户端，与Zookeeper提供的原生客户端相比，Curator的抽象层次更高，简化了Zookeeper客户端的开发量
 2. 已有互联网公司(例如：Pinterest，Airbnb)使用它来进行服务注册与发现
 3. 支持多语言的客户端
 4. 通过Watcher机制实现Push模型，服务注册信息的变更能够及时通知服务消费方

![Service discovery](https://github.com/benson-git/wiki-docs/blob/master/images/server%20discovery.png)


