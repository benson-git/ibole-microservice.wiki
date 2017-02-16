# **iBole-microservice架构设计文档**


## 微服务框架设计

### RPC框架选型和封装

  基于gRPC的以下几大特性，选择gRPC作为微服务框架的RPC实现.
- 高性能、通用的开源RPC框架
- 由Google主要面向移动应用开发
- 基于ProtoBuf(Protocol Buffers)序列化协议开发，且支持众多开发语言
- 基于HTTP/2标准设计，带来诸如双向流控、头部压缩、单TCP连接上的多路复用请求等特性
- 相比其他RPC框架，其在移动设备上表现更好，更省电和节省空间占用

### 服务注册和发现设计
![Service discovery](https://github.com/benson-git/wiki-docs/blob/master/images/server%20discovery.png)


