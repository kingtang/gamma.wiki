# 快速入门
提供一个最简单微服务调用示例，详细代码可参见[demo工程](https://github.com/kingtang/gamma/tree/master/gamma.demo)
## 环境依赖
> JDK1.7及以上
> Maven
> Eclipse
## 调用示例
### 启动注册中心
gamma默认采用zookeeper实现服务注册和发现，当然也可以扩展实现其他注册中心比如etcd、consul之类，这里以zookeeper为例，下载zookeeper软件包并启动，假设服务端端口为2181（默认）。
### 编写服务api
`public interface HelloService`    
    `{`    
            `String sayHello(String request);`    
    `}`
