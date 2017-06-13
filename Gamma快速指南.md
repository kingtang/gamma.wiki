# 快速入门
提供一个最简单的微服务调用示例，详细代码可参见[demo工程](https://github.com/kingtang/gamma/tree/master/gamma.demo)
## 环境依赖
* > JDK1.7及以上
* > Maven
* > Eclipse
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
### 导出服务
在服务端的代码工程src/main/resources下新建META/spring/gamma-exporter.xml文件，内容如下：
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:gamma="http://gamma.caesar.com/schema/gamma"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://gamma.caesar.com/schema/gamma
        http://gamma.caesar.com/schema/gamma/gamma.xsd">

	<bean id="helloImpl" class="com.king.caesar.gamma.demo.server.HelloServiceImpl" />
	<gamma:exporter name="helloService"
		interface="com.king.caesar.gamma.demo.api.HelloService" ref="helloImpl">
	</gamma:exporter>
</beans>
```
其中的gamma:exporter表示发布服务，发布的服务名称是helloService，实现的接口是`com.king.caesar.gamma.demo.api.HelloService`，具体实现为helloImpl。
### 配置gamma.properties
在classpath下新建gamma.properties文件配置服务注册中心、服务IP和Port等信息，下面是一个最简的配置：
```
#all time unit is millisecond
registry.connect.timeout=2000
registry.session.timeout=2000
registry.address=127.0.0.1:2181
application=beta
gamma.address=127.0.0.1:5451
```
gamma.address表示服务的ip和端口，application表示应用名称，registry.address表示注册中心的地址。
### 配置startup.xml
startup.xml文件用于启动gamma框架，下面是一个最简配置：
```
<?xml version="1.0" encoding="UTF-8"?>
<Startup>
	<ContextParam>
		<name>springConfigLocations</name>
		<value>
			classpath*:/META-INF/spring/*-exporter.xml,classpath*:/META-INF/spring/gamma-connector.xml,classpath*:/META-INF/spring/gamma-engine.xml,classpath*:/META-INF/spring/gamma-rpc.xml
		</value>
	</ContextParam>
</Startup>
```
上面配置的为spring的context location文件信息。
### 启动服务端
下面的几行代码负责启动服务端：
```
package com.king.caesar.gamma.demo.server;

import com.king.caesar.gamma.Bootstrap;

public class ServerStartup
{
    public static void main(String[] args)
    {
        System.err.println("Begin to start server...");
        Bootstrap bootstrap = new Bootstrap();
        bootstrap.init();
        bootstrap.start();
    }
}
```
至此服务端已经配置并启动成功。
### 客户端实现
pom文件添加依赖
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
### 客户端配置
客户端配置参见服务端的gamma.properties和startup.xml配置
### 启动客户端
启动客户端只需要下面几行代码：
```
package com.king.caesar.gamma.demo.client;

import org.springframework.context.ApplicationContext;

import com.king.caesar.gamma.Bootstrap;
import com.king.caesar.gamma.core.util.ContextHolder;
import com.king.caesar.gamma.demo.api.HelloService;

/**
 * 客户端
 * @author Administrator
 *
 */
public class Startup {
	public static void main(String[] args) {
		System.err.println("Begin to start...");
		Bootstrap bootstrap = new Bootstrap();
		bootstrap.init();
		bootstrap.start();
		ApplicationContext context = ContextHolder.getContext();
		HelloService bean = (HelloService) context.getBean("hello");
		String response = bean.sayHello("hello!");
		System.out.println(response);
	}
}
```
至此客户端启动成功，并完成远程调用。
