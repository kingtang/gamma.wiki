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
```
package com.king.caesar.gamma.demo.api;

public interface HelloService
{
    String sayHello(String request);
}
```
### 导入服务api
在src/main/resources下新建META-INF/sring/gamma-importer.xml文件其中的内容如下
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:gamma="http://gamma.caesar.com/schema/gamma"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://gamma.caesar.com/schema/gamma
        http://gamma.caesar.com/schema/gamma/gamma.xsd">

	<gamma:importer name="hello"
		interface="com.king.caesar.gamma.demo.api.HelloService"
		remoteServiceId="helloService">
	</gamma:importer>
</beans>
```
其中gamma:importer表示导入某个服务，本地服务名为hello，服务实现的接口为`com.king.caesar.gamma.demo.api.HelloService`，远程的服务名为helloService。
### 服务端实现
pom文件需要添加依赖
```
<dependency>
    	<groupId>com.king.caesar</groupId>
    	<artifactId>gamma.demo.api</artifactId>
    	<version>1.0.0</version>
    </dependency>
    <dependency>
    	<groupId>com.king.caesar</groupId>
    	<artifactId>gamma.spring</artifactId>
    </dependency>
     <dependency>
    	<groupId>com.king.caesar</groupId>
    	<artifactId>gamma.connector</artifactId>
    </dependency>
```
服务实现很简单仅仅是打印出"request hello..."并返回原请求。
```
package com.king.caesar.gamma.demo.server;

import com.king.caesar.gamma.demo.api.HelloService;

public class HelloServiceImpl implements HelloService
{
    
    @Override
    public String sayHello(String request)
    {
        System.out.println("request hello...");
        return request;
    }
    
}
```
