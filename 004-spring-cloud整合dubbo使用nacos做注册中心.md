# nacos安装和启动请看
[nacos简单入个门](https://juejin.cn/post/7119484969621127205)

# nacos 需要准备的地方

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658066409358-b1ad1b34-2865-4208-b9c8-c49709f81d29.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=295&id=udef314b8&name=image.png&originHeight=295&originWidth=1219&originalType=binary&ratio=1&rotation=0&showTitle=false&size=25824&status=done&style=none&taskId=uead01c81-90f6-43e7-b148-d804b102f70&title=&width=1219)

# 创建父工程

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.zhazha</groupId>
    <artifactId>spring-nacos-parent</artifactId>
    <packaging>pom</packaging>
    <version>1.0-SNAPSHOT</version>
    <modules>
        <module>spring-cloud-nacos-dubbo-producer</module>
        <module>spring-cloud-nacos-dubbo-api</module>
        <module>spring-cloud-nacos-dubbo-consumer</module>
    </modules>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.alibaba.boot</groupId>
                <artifactId>nacos-discovery-spring-boot-actuator</artifactId>
                <version>0.2.11</version>
            </dependency>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>2.7.1</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>2021.0.3</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            <dependency>
                <groupId>com.alibaba.cloud</groupId>
                <artifactId>spring-cloud-alibaba-dependencies</artifactId>
                <version>2021.1</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

</project>
```

# 创建 api 项目

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658065789652-2f328878-21f8-481b-a427-5000dbd91732.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=369&id=u6fb088a1&name=image.png&originHeight=369&originWidth=741&originalType=binary&ratio=1&rotation=0&showTitle=false&size=38448&status=done&style=none&taskId=u410378db-129c-4c0a-8963-4ac1f834311&title=&width=741)

这个项目主要是给服务的提供方和消费方提供一个公共的接口协议（接口参数）
# 服务的提供方

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>spring-nacos-parent</artifactId>
        <groupId>com.zhazha</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>spring-cloud-nacos-dubbo-producer</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-bootstrap</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-dubbo</artifactId>
        </dependency>
        <dependency>
            <groupId>com.zhazha</groupId>
            <artifactId>spring-cloud-nacos-dubbo-api</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

</project>
```

`bootstrap.yml` 这个文件主要给后期将我们的 `application.yml`配置上传到 `nacos`上

```yaml
spring:
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        file-extension: yaml
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
```

`application.yml` 

```yaml
server:
  port: 8080
spring:
  main:
    allow-bean-definition-overriding: true
    allow-circular-references: true
  application:
    name: dubbo-producer
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        # 这个只能修改 dubbo-producer 注册到 nacos的分组，不会修改 dubbo 注册到 nacos 的分组
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
        # 这个只能修改 dubbo-producer 注册到 nacos 的分组，不会修改dubbo注册到 nacos 的分组
        group: spring-cloud
        username: nacos
        password: nacos
dubbo:
  scan:
    base-packages: com.zhazha.producer.service.impl
  protocol:
    # dubbo 协议名称
    name: dubbo
    # dubbo 协议端口（ -1 表示自增端口，从 20880 开始）
    port: -1
  registry:
    address: nacos://127.0.0.1:8848
    # 修改 dubbo 在 nacos 上的命名空间
    parameters[namespace]: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
    # 修改 dubbo 在 nacos 上的分组
    group: spring-cloud
  application:
    # 关闭 dubbo 在线运维功能，该功能主要通过 telnet 方式进行服务的权重调整
    qos-enable: false
```

> 注意看注释的地方


```java
package com.zhazha.producer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class NacosDubboProducerApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(NacosDubboProducerApplication.class, args);
	}
	
}

package com.zhazha.producer.service.impl;

import com.zhazha.api.HelloService;
import lombok.extern.slf4j.Slf4j;
import org.apache.dubbo.config.annotation.DubboService;

@DubboService
@Slf4j
public class HelloServiceImpl implements HelloService {
	@Override
	public String sayHi() {
		log.info("nacos-dubbo-producer");
		return "nacos-dubbo-producer";
	}
}
```

服务的提供方步骤结束

# 服务的消费方


```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <parent>
        <artifactId>spring-nacos-parent</artifactId>
        <groupId>com.zhazha</groupId>
        <version>1.0-SNAPSHOT</version>
    </parent>
    <modelVersion>4.0.0</modelVersion>

    <artifactId>spring-cloud-nacos-dubbo-consumer</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-bootstrap</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-devtools</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-dubbo</artifactId>
        </dependency>
        <dependency>
            <groupId>com.zhazha</groupId>
            <artifactId>spring-cloud-nacos-dubbo-api</artifactId>
            <version>1.0-SNAPSHOT</version>
        </dependency>
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
        </dependency>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
        </dependency>
    </dependencies>

</project>
```

`bootstrap.yml`

```yaml
spring:
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        file-extension: yaml
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
```

`application.yml`

```yaml
server:
  port: 8081
spring:
  main:
    allow-bean-definition-overriding: true
    allow-circular-references: true
  application:
    name: dubbo-consumer
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        # 这个只能修改 dubbo-producer 注册到 nacos的分组，不会修改 dubbo 注册到 nacos 的分组
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
        # 这个只能修改 dubbo-producer 注册到 nacos 的分组，不会修改dubbo注册到 nacos 的分组
        group: spring-cloud
        username: nacos
        password: nacos
dubbo:
#  scan:
#    base-packages: com.zhazha.producer.service.impl
  protocol:
    # dubbo 协议名称
    name: dubbo
    # dubbo 协议端口（ -1 表示自增端口，从 20880 开始）
    port: -1
  registry:
    address: nacos://127.0.0.1:8848
    # 修改 dubbo 在 nacos 上的命名空间
    parameters[namespace]: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
    # 修改 dubbo 在 nacos 上的分组
    group: spring-cloud
  application:
    # 关闭 dubbo 在线运维功能，该功能主要通过 telnet 方式进行服务的权重调整
    qos-enable: false
```
> 注意上面注释的地方


```java
package com.zhazha.consumer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;

@SpringBootApplication
@EnableDiscoveryClient
public class NacosDubboConsumerApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(NacosDubboConsumerApplication.class, args);
	}
	
}

package com.zhazha.consumer.controller;

import com.zhazha.api.HelloService;
import org.apache.dubbo.config.annotation.DubboReference;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DubboController {
	
	@DubboReference
	private HelloService helloService;
	
	@GetMapping("sayHi")
	public String sayHi() {
		return helloService.sayHi();
	}
	
}
```
项目需要准备的就这些了

调用成功：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658066495225-d1436dd7-1da2-437c-aa39-ba3aeea8e36f.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=122&id=u7a8158d7&name=image.png&originHeight=122&originWidth=310&originalType=binary&ratio=1&rotation=0&showTitle=false&size=4939&status=done&style=none&taskId=u0847c12c-ed2f-48e4-be0c-40711361064&title=&width=310)

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658066554404-caf9ee40-e71e-40b9-89f0-53605cd75b00.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=499&id=u21219e97&name=image.png&originHeight=499&originWidth=1299&originalType=binary&ratio=1&rotation=0&showTitle=false&size=62954&status=done&style=none&taskId=u680acc74-b678-4a2f-8e91-a7d658ea666&title=&width=1299)

同时 `dubbo `也会在 配置中心记录一些数据

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658067274591-1439923c-cbb4-4790-af0e-b9d8c5aa072b.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=514&id=ubbec79f6&name=image.png&originHeight=514&originWidth=1261&originalType=binary&ratio=1&rotation=0&showTitle=false&size=70640&status=done&style=none&taskId=u4dda1dcf-e710-4658-aed1-50a5b06c141&title=&width=1261)

# 配置上传到 `nacos`

现在将`application.yml`内的内容上传到 `nacos`配置中心上

## 创建专用于配置的命名空间

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658070492995-9e38b909-bbe3-4464-9949-7b55ff9e93af.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=41&id=ALwKy&name=image.png&originHeight=41&originWidth=976&originalType=binary&ratio=1&rotation=0&showTitle=false&size=4562&status=done&style=none&taskId=u23bdf8bb-95d2-47cf-83ed-64cf3fc778a&title=&width=976)

## 提供方配置修改


> 忘记 `dubbo` 会占用配置中心了，所以另外新建一个，


`bootstrap.yml`

```yaml
spring:
  application:
    name: dubbo-producer
  main:
    allow-bean-definition-overriding: true
    allow-circular-references: true
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        file-extension: yaml
        namespace: de98a7a1-8814-44c5-a635-e19872132371
        username: nacos
        password: nacos
```

`application.yml`

```yaml
server:
  port: 8080
```


去新建配置：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658070512334-40122aeb-0137-4e20-9478-6cb249adad60.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=363&id=u3d2538ff&name=image.png&originHeight=363&originWidth=1207&originalType=binary&ratio=1&rotation=0&showTitle=false&size=41675&status=done&style=none&taskId=u5aa011dc-e87a-4a57-99ba-f3b11bf5918&title=&width=1207)

`dubbo-producer.yaml`填入内容：
```yaml
spring:
  application:
    name: dubbo-producer
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        # 这个只能修改 dubbo-producer 注册到 nacos的分组，不会修改 dubbo 注册到 nacos 的分组
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
        # 这个只能修改 dubbo-producer 注册到 nacos 的分组，不会修改dubbo注册到 nacos 的分组
        group: spring-cloud
dubbo:
  scan:
    base-packages: com.zhazha.producer.service.impl
  protocol:
    # dubbo 协议名称
    name: dubbo
    # dubbo 协议端口（ -1 表示自增端口，从 20880 开始）
    port: -1
  registry:
    address: nacos://127.0.0.1:8848
    # 修改 dubbo 在 nacos 上的命名空间
    parameters[namespace]: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
    # 修改 dubbo 在 nacos 上的分组
    group: spring-cloud
```

## 消费方配置修改

`bootstrap.yml`

```yaml
spring:
  application:
    name: dubbo-consumer
  main:
    allow-bean-definition-overriding: true
    allow-circular-references: true
  cloud:
    nacos:
      config:
        server-addr: 127.0.0.1:8848
        file-extension: yaml
        namespace: de98a7a1-8814-44c5-a635-e19872132371
        username: nacos
        password: nacos
```

`application.yml` 

```yaml
server:
  port: 8081
```

在nacos上创建`dubbo-consumer.yaml`

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658071318656-03c05d86-7e81-42a3-94db-962367e0d671.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=288&id=u93b9ccfd&name=image.png&originHeight=288&originWidth=1146&originalType=binary&ratio=1&rotation=0&showTitle=false&size=36512&status=done&style=none&taskId=u315f1465-6c06-4827-8b46-ced26742265&title=&width=1146)

```yaml
spring:
  application:
    name: dubbo-consumer
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        # 这个只能修改 dubbo-producer 注册到 nacos的分组，不会修改 dubbo 注册到 nacos 的分组
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
        # 这个只能修改 dubbo-producer 注册到 nacos 的分组，不会修改dubbo注册到 nacos 的分组
        group: spring-cloud
        username: nacos
        password: nacos
dubbo:
#  scan:
#    base-packages: com.zhazha.producer.service.impl
  protocol:
    # dubbo 协议名称
    name: dubbo
    # dubbo 协议端口（ -1 表示自增端口，从 20880 开始）
    port: -1
  registry:
    address: nacos://127.0.0.1:8848
    # 修改 dubbo 在 nacos 上的命名空间
    parameters[namespace]: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
    # 修改 dubbo 在 nacos 上的分组
    group: spring-cloud
  application:
    # 关闭 dubbo 在线运维功能，该功能主要通过 telnet 方式进行服务的权重调整
    qos-enable: false
```

最后<br />![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658071365931-00c110cd-f06e-4db3-a47a-0dad2365bb4a.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=110&id=u237f9edf&name=image.png&originHeight=110&originWidth=290&originalType=binary&ratio=1&rotation=0&showTitle=false&size=4897&status=done&style=none&taskId=u6e0c5ec8-03b2-4e2f-93dc-75cb32b0945&title=&width=290)


> 前面的入门篇已经讲过了，nacos配置中心的名字必须怎样，回到入门篇去看
> ![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658071480730-ea171f53-4c6f-4a89-a67b-8162d8022718.png#clientId=u7b335860-d96f-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=120&id=u012b0560&name=image.png&originHeight=120&originWidth=762&originalType=binary&ratio=1&rotation=0&showTitle=false&size=14606&status=done&style=none&taskId=uf25831bd-46e6-47a7-b742-008c8abd9bf&title=&width=762)

