# `nacos`学习

## 一、`nacos`是什么？

`Nacos` 英文全称为 `Dynamic Naming and Configuration Service`，是一个由阿里巴巴团队使用 Java 语言开发的开源项目。

`Nacos` 是一个更易于帮助构建云原生应用的动态**服务发现**、**配置管理**和**服务管理**平台（参考自 [Nacos 官网](https://nacos.io/zh-cn/index.html)）。

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657441993639-1534e0ae-e77f-414b-8c62-e5811e5a9c91.png#clientId=ueea96cbc-e05b-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=125&id=u01b59cfe&name=image.png&originHeight=125&originWidth=772&originalType=binary&ratio=1&rotation=0&showTitle=false&size=27107&status=done&style=none&taskId=u26918937-4b2e-44bb-b25c-fdb3c4f0512&title=&width=772)

> 总结下来主要做三件事：
> 1. 动态服务发现
> 2. 服务管理
> 3. 配置管理


### `nacos `名字的由来（了解）

`Nacos` 的命名是由 3 部分组成：

| 组成部分 | 全称 | 描述 |
| --- | --- | --- |
| `Na` | `naming/nameServer` | 即服务注册中心，与 `Spring Cloud Eureka`<br /> 的功能类似。 |
| `co` | `configuration` | 即配置中心，与 `Spring Cloud Config`<br />+`Spring Cloud Bus`<br /> 的功能类似。 |
| `s` | `service` | 即服务，表示 `Nacos`<br /> 实现的服务注册中心和配置中心都是以服务为核心的。 |


我们可以将 `Nacos` 理解成服务注册中心和配置中心的组合体，它可以替换 [Eureka](http://m.biancheng.net/springcloud/eureka.html) 作为服务注册中心，实现服务的注册与发现；还可以替换 [Spring Cloud Config](http://m.biancheng.net/springcloud/config.html) 作为配置中心，实现配置的动态刷新。

`Nacos` 作为服务注册中心经历了十年“双十一”的洪峰考验，具有简单易用、稳定可靠、性能卓越等优点，可以帮助用户更敏捷、容易地构建和管理微服务应用。

`Nacos` 支持几乎所有主流类型“服务”的发现、配置和管理：

- [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [gRPC ](https://grpc.io/docs/what-is-grpc/core-concepts#service-definition)& [Dubbo RPC Service](https://dubbo.apache.org/zh/)
- `Spring Cloud RESTful Service`

转载自：[Nacos：Spring Cloud Alibaba服务注册与配置中心（非常详细） (biancheng.net)](http://m.biancheng.net/springcloud/nacos.html)

![](https://nacos.io/img/nacosMap.jpg#crop=0&crop=0&crop=1&crop=1&id=BJikK&originHeight=1198&originWidth=1880&originalType=binary&ratio=1&rotation=0&showTitle=false&status=done&style=none&title=)


## 二、为什么使用`Nacos`？

> 或者说 `nacos` 有什么优势？


1.  `eureka 2.0`闭源 
2.  开箱即用，上手简洁，暂时也没发现有太大的坑 
3.  `nacos`使用的`raft`协议,`nacos`集群的一致性要远大于`eureka`集群 
4.  因为`nacos`功能更加丰富，社区更加活跃 
5.  背靠国内大厂（经受双十一的考验），中英文文档 
6.  界面美观 
7. 支持 `k8s` 

## 三、`nacos`的架构

### 基本架构及概念（了解）

![](https://cdn.nlark.com/yuque/0/2019/jpeg/338441/1561217892717-1418fb9b-7faa-4324-87b9-f1740329f564.jpeg#crop=0&crop=0&crop=1&crop=1&id=gZBvR&originHeight=500&originWidth=1100&originalType=binary&ratio=1&rotation=0&showTitle=false&status=done&style=none&title=)

这张图通过三个部分查看

第一个部分是 `Multi-Datacenter Nacos Cluster` 的 `Nacos Server` 这是 `Nacos` 的核心

第二部分是 `Nacos` 的 `Console` 控制中心

第三部分是外部的 `Provider`、`Consumer`

- `Nameserver`：解决`namespace`到`clusterid`的路由问题，解决用户环境与`nacos`物理环境映射问题
- `Provider APP`：是指提供可复用和可调用服务的应用方。
- `Comsumer APP`：是指会发起对某个服务调用的应用方。
- `OpenAPI`：暴露标准`Rest`风格`HTTP`接口，简单易用，方便多语言集成
- `Naming Service`：提供分布式系统中所有对象(`Object`)、实体(`Entity`)的“名字”到关联的元数据之间的映射管理服务，例如 `ServiceName` -> `Endpoints Info, Distributed Lock Name` -> `Lock Owner/Status Info`, `DNS Domain Name` -> `IP List`, 服务发现和 `DNS` 就是名字服务的2大场景。
- `Configuration Service`：在服务或者应用运行过程中，提供动态配置或者元数据以及配置管理的服务提供者。
- 一致性协议：解决不同数据，不同一致性要求情况下，不同一致性机制
- `Console`：易用控制台，做服务管理、配置管理等操作

### 逻辑架构及组件介绍（了解）

![](https://cdn.nlark.com/yuque/0/2022/png/25601973/1646715315872-7ee3679a-e66e-49e9-ba9f-d24168a86c14.png#crop=0&crop=0&crop=1&crop=1&id=i5h9H&originHeight=621&originWidth=891&originalType=binary&ratio=1&rotation=0&showTitle=false&status=done&style=none&title=)

- 服务管理：实现服务`CRUD`，域名`CRUD`，服务健康状态检查，服务权重管理等功能
- 配置管理：实现配置管`CRUD`，版本管理，灰度管理，监听管理，推送轨迹，聚合数据等功能
- 元数据管理：提供元数据`CURD` 和打标能力
- 插件机制：实现三个模块可分可合能力，实现扩展点`SPI`机制
- 事件机制：实现异步化事件通知，`sdk`数据变化异步通知等逻辑
- 日志模块：管理日志分类，日志级别，日志可移植性（尤其避免冲突），日志格式，异常码+帮助文档
- 回调机制：`sdk`通知数据，通过统一的模式回调用户处理。接口和数据结构需要具备可扩展性
- 寻址模式：解决`ip`，域名，`nameserver`、广播等多种寻址模式，需要可扩展
- 推送通道：解决server与存储、`server`间、`server`与`sdk`间推送性能问题
- 容量管理：管理每个租户，分组下的容量，防止存储被写爆，影响服务可用性
- 流量管理：按照租户，分组等多个维度对请求频率，长链接个数，报文大小，请求流控进行控制
- 缓存机制：容灾目录，本地缓存，`server`缓存机制。容灾目录使用需要工具
- 启动模式：按照单机模式，配置模式，服务模式，`dns`模式，或者`all`模式，启动不同的程序`+UI`
- 一致性协议：解决不同数据，不同一致性要求情况下，不同一致性机制
- 存储模块：解决数据持久化、非持久化存储，解决数据分片问题
- `Nameserver`：解决`namespace`到`clusterid`的路由问题，解决用户环境与`nacos`物理环境映射问题
- `CMDB`：解决元数据存储，与三方`cmdb`系统对接问题，解决应用，人，资源关系
- `Metrics`：暴露标准`metrics`数据，方便与三方监控系统打通
- `Trace`：暴露标准`trace`，方便与`SLA`系统打通，日志白平化，推送轨迹等能力，并且可以和计量计费系统打通
- 接入管理：相当于阿里云开通服务，分配身份、容量、权限过程
- 用户管理：解决用户管理，登录，`sso`等问题
- 权限管理：解决身份识别，访问控制，角色管理等问题
- 审计系统：扩展接口方便与不同公司审计系统打通
- 通知系统：核心数据变更，或者操作，方便通过`SMS`系统打通，通知到对应人数据变更
- `OpenAPI`：暴露标准`Rest`风格`HTTP`接口，简单易用，方便多语言集成
- `Console`：易用控制台，做服务管理、配置管理等操作
- `SDK`：多语言`sdk`
- `Agent`：`dns-f`类似模式，或者与`mesh`等方案集成
- `CLI`：命令行对产品进行轻量化管理，像`git`一样好用

### `nacos` 目前的功能

[feature-list (nacos.io)](https://nacos.io/zh-cn/docs/feature-list.html)

### `nacos`两大组件

与 `Eureka` 类似，`Nacos` 也采用 `CS`（`Client/Server`，客户端/服务器）架构，它包含两大组件，如下表。

| 组件 | 描述 | 功能 |
| --- | --- | --- |
| `Nacos Server` | `Nacos`<br /> 服务端，与 `Eureka Server`<br /> 不同，`Nacos Server`<br /> 由阿里巴巴团队使用 `Java`<br /> 语言编写并将 `Nacos Server`<br /> 的下载地址给用户，用户只需要直接下载并运行即可。 | `Nacos Server`<br /> 可以作为服务注册中心，帮助 `Nacos Client`<br /> 实现服务的注册与发现。 |
|  |  | `Nacos Server`<br /> 可以作为配置中心，帮助 `Nacos Client`<br /> 在不重启的情况下，实现配置的动态刷新。 |
| `Nacos Client` | `Nacos`<br /> 客户端，通常指的是微服务架构中的各个服务，由用户自己搭建，可以使用多种语言编写。 | `Nacos Client`<br /> 通过添加依赖 `spring-cloud-starter-alibaba-nacos-discovery`<br />，在服务注册中心（`Nacos Server`<br />）中实现服务的注册与发现。 |
|  |  | `Nacos Client`<br /> 通过添加依赖 `spring-cloud-starter-alibaba-nacos-config`<br />，在配置中心（`Nacos Server`<br />）中实现配置的动态刷新。 |


### `CAP`原则

`CAP`原理主要讲的是在一个分布式系统中的一致性（`Consistency`），可用性（`Availability`）和分区容忍性（也称分区容错性）（`Partition tolerance`），这三点只能满足两点

其中

①一致性：对于客户端的每次读操作，要么读到的是最新的数据，要么读取失败。换句话说，一致性是站在分布式系统的角度，对访问本系统的客户端的一种承诺：要么我给您返回一个错误，要么我给你返回绝对一致的最新数据，不难看出，其强调的是数据正确。

②可用性：任何客户端的请求都能得到响应数据，不会出现响应错误。换句话说，可用性是站在分布式系统的角度，对访问本系统的客户的另一种承诺：我一定会给您返回数据，不会给你返回错误，但不保证数据最新，强调的是不出错。

③分区容忍性：由于分布式系统通过网络进行通信，网络是不可靠的。当任意数量的消息丢失或延迟到达时，系统仍会继续提供服务，不会挂掉。换句话说，分区容忍性是站在分布式系统的角度，对访问本系统的客户端的再一种承诺：我会一直运行，不管我的内部出现何种数据同步问题，强调的是不挂掉。


可以看出这三点中有一点必须满足，`分区容忍性Partition tolerance`，否则系统只要丢失掉一个节点，整个分布式系统都将无法工作

所以对于一个分布式组件来说，要么满足`AP`，要么满足`CP`

而众所周知的 `zookeeper` 满足了 `CP`，抛弃了 `A`

`Eurake`满足了 `AP`，保证了 `C` 的最终一致性

而本文 的 `nacos` 默认启动 `AP`，同时也支持`CP`

### `nacos`和一致性算法

#### 为什么 `nacos` 需要一致性算法？

`nacos` 为了尽量减少用户的部署和运营成本，做到用户只需要一个包就可以快速启动`nacos`单机或者集群，因此 `nacos` 需要存储一些数据。

`nacos`在单机下存储数据问题不大，但是在集群下就需要一些一致性算法帮助各个节点进行数据同步，就不得不引入现存的一些共识算法咯

### 为什么 `nacos` 选择`raft`以及`distro`？

#### raft共识算法

`raft` 协议简单入门看这里：（了解）

[https://juejin.cn/post/7116445621082390565](https://juejin.cn/post/7116445621082390565)

- `nacos`作为**服务发现注册中心**而言：

而服务发现注册中心**必须要保证可用性**，而**强一致性协议的情况下，如果集群可用的节点数没有过半的话，可能导致注册中心在部分时间内不可用**

所以最终`nacos`选择了 `AP` 并配合 **最终一致性** 作为 服务发现注册中心 的底层共识算法

> 以上针对 `nacos` 非持久化数据而言，对于持久化数据来说，就不需要选择`AP`，可以配合强一致性共识算法


- `nacos` 作为配置中心的而言：

配置数据中心必须保证绝大多数节点的配置都是一致的，否则可能导致配置不同或者配置丢失引起分布式系统中的节点出现严重的问题，所以对于配置数据中心而言，配置必须使用强一致性

所以 `nacos` 同时支持 `AP` 和 `CP`

那为什么 `nacos` 选择 `raft` 和 `distro` 呢？

首先 `raft` 是强一致性共识算法，而且很好理解，其次 `nacos` 背靠阿里，实现了另一套基于`raft`的算法 `JRaft`

`JRaft`支持多 `RaftGroup`, 也可以为 `nacos` 后面提供多数据分片带来了可能

#### `distro`协议

`**distro**`** 协议是阿里巴巴自研的⼀个最终⼀致性协议**，而最终⼀致性协议有很多，比如 `Gossip`、 `Eureka` 内的数据同步算法。而 `distro` 算法是集 `Gossip` 以及 `Eureka` 协议的优点并加以优化而出来的，对于原生的 `Gossip`，**由于随机选取发送消息的节点，也就不可避免的存在消息重复发送给同⼀节点的情况，增加了网络的传输的压力，也给消息节点带来额外的处理负载**，而 `distro` 算法引入了 `Server` 的概念，**每个节点负责⼀部分数据以及将自己的数据同步给其他节点，有效的降低了消息冗余的问题**。


## 四、怎么装？

去 `git` 上下载

[Release 2.1.0 (Apr 29, 2022) · alibaba/nacos (github.com)](https://github.com/alibaba/nacos/releases/tag/2.1.0)

### `Linux/Unix/Mac`下启动方式

启动命令(`standalone`代表着单机模式运行，非集群模式):

```
sh startup.sh -m standalone
```

如果您使用的是`ubuntu`系统，或者运行脚本报错提示[[符号找不到，可尝试如下运行：

```
bash startup.sh -m standalone
```

### `window`下启动

请进入目录 `D:\programs\env\nacos-server-2.1.0_2\nacos\bin`

```shell
./startup.cmd -m standalone
```

单机启动

可以在控制台看到

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657181364726-95756a64-6c81-43ec-a129-c61afba2546b.png#clientId=ud304f2b6-ce05-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=234&id=qutuU&name=image.png&originHeight=234&originWidth=905&originalType=binary&ratio=1&rotation=0&showTitle=false&size=65259&status=done&style=none&taskId=u95afa9b1-cecb-438d-b15b-d92ad522b13&title=&width=905)

> 这里我使用的是 `docker` 安装的 `nacos`，后面会讲


> ~~这里有个坑，~~`~~application.properties~~`~~里面的几个属性都是无效的，不知道是不是我没弄清楚什么。。。~~

> 可以在`bootstrap.yml`中配置


```properties
nacos.config.data-id=example
nacos.config.group=DEFAULT_GROUP
nacos.config.auto-refresh=true
```
[<br />](http://localhost:8080/config/get)
### `docker`上安装`nacos`的坑

如果你选择在 `docker` 上安装 `nacos` ， 你只需要下载 `nacos/nacos-server` 这个镜像包

然后你会看到 `docker hub` 上的 `quick start`:

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657181445041-234cac80-4d6d-41f9-a2d9-380210202520.png#clientId=ud304f2b6-ce05-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=128&id=D2SJD&name=image.png&originHeight=128&originWidth=802&originalType=binary&ratio=1&rotation=0&showTitle=false&size=21012&status=done&style=none&taskId=u60f6a2a0-c65e-4ee8-aab9-4bc1e40e526&title=&width=802)

你跟着做，你会发现 `nacos` 启动成功了，但你 `spring-boot` 项目怎么都无法启动成功

如果你回到 `nacos` 官方文档，又会看到另一个方式：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657181460500-8f4bbe93-30c7-423c-a52f-d47f6335cb86.png#clientId=ud304f2b6-ce05-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=463&id=Oromh&name=image.png&originHeight=463&originWidth=650&originalType=binary&ratio=1&rotation=0&showTitle=false&size=58859&status=done&style=none&taskId=u73616271-4ee1-49ba-9641-fd43fee289c&title=&width=650)

需要你去 `github` 上 `clone` 项目

如果你没梯子，会很麻烦，而且也很复杂

那我只想要 `docker hub` 上的 `nacos` 怎么办？

[nacos-group/nacos-docker: This project contains a Docker image meant to facilitate the deployment of Nacos . (github.com)](https://github.com/nacos-group/nacos-docker)

看上面网址

这里会有个 `quick start`：

`docker run --name nacos-quick -e MODE=standalone -p 8848:8848 -p 9848:9848 -d nacos/nacos-server:2.0.2`

你会发现问题

多了个端口 `9848`

对， 这才是对的。。。

然后你回去看 `nacos` 的镜像配置

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657181483633-cb6fb686-13b9-4dd2-bc01-69e1b5ce9d10.png#clientId=ud304f2b6-ce05-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=34&id=AX7cD&name=image.png&originHeight=34&originWidth=475&originalType=binary&ratio=1&rotation=0&showTitle=false&size=11291&status=done&style=none&taskId=ua4193d55-fc9a-4e01-968e-c2fcb9b381b&title=&width=475)

咦，不是只暴露了一个端口么？ 怎么还要另一个端口？

答案在这里：

[Nacos 2.0.0 兼容性文档](https://nacos.io/zh-cn/docs/2.0.0-compatibility.html)

`Nacos2.0`版本相比`1.X`新增了`gRPC`的通信方式，因此需要增加`2个端口`。新增端口是在配置的主端口`(server.port)`基础上，进行一定偏移量自动生成。

| 端口 | 与主端口的偏移量 | 描述 |
| --- | --- | --- |
| `9848` | `1000` | 客户端`gRPC`<br />请求服务端端口，用于客户端向服务端发起连接和请求 |
| `9849` | `1001` | 服务端`gRPC`<br />请求服务端端口，用于服务间同步等 |


> 好吧，我直接 `nacos 2.1` 的，谁会没事去关注兼容问题，害~ 我没话说了，下次一定跟官网走。。。


### `github `上 `nacos-docker` 需要注意的地方


在`github`上的 `nacos-docker` 这个项目会三种方式告诉你如何启动 `nacos`

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657446556221-8aaf31a8-6d18-4620-b9e2-ee54b497ba3d.png#clientId=ueea96cbc-e05b-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=402&id=u7108e94d&name=image.png&originHeight=402&originWidth=864&originalType=binary&ratio=1&rotation=0&showTitle=false&size=21063&status=done&style=none&taskId=u1840a414-3522-4761-a4cc-604eeb13429&title=&width=864)

- 单机模式 `Derby`:     这种模式是极简模式，数据没法持久化存储，适合开发环境。
- 单机模式 `MySQL`:(支持`MySQL5.7`和`MySQL8.0`，我们这里学习`MySQL5.7`安装模式，因为当前主流还是`MySQL5.7`)     这种模式支持数据持久化，数据会存储到MySQL中，适合生产环境。
- 集群模式:     这种模式适合生产环境并且服务节点个数较多，不存在单点故障问题。

> 注意上面使用 `mysql `的方式启动需要 `mysql `表结构，而表结构在 `nacos `官方的项目中
> [https://github.com/alibaba/nacos/blob/develop/config/src/main/resources/META-INF/nacos-db.sql](https://github.com/alibaba/nacos/blob/develop/config/src/main/resources/META-INF/nacos-db.sql)


## 四、`springboot`整合`nacos`

### `nacos`配置中心

nacos上面需要这样：

1. 新建命名空间

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657979415487-8a349057-a7e2-4318-a8da-892fd9ba51de.png#clientId=u5fdb570e-0421-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=302&id=u603931be&name=image.png&originHeight=302&originWidth=1178&originalType=binary&ratio=1&rotation=0&showTitle=false&size=20460&status=done&style=none&taskId=uc14d1ca5-6531-448a-bdd7-8de4c7ba5b9&title=&width=1178)


![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657979496082-688577f1-ab62-4081-8836-6f8b62488285.png#clientId=u5fdb570e-0421-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=323&id=u53966d78&name=image.png&originHeight=323&originWidth=1266&originalType=binary&ratio=1&rotation=0&showTitle=false&size=41931&status=done&style=none&taskId=u3c43da5f-13bd-4709-a6d5-640cf83f62f&title=&width=1266)

配置列表的内容是：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657979531539-895f855b-cb17-4b60-8e54-4190685f92b6.png#clientId=u5fdb570e-0421-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=448&id=u357c1cff&name=image.png&originHeight=448&originWidth=786&originalType=binary&ratio=1&rotation=0&showTitle=false&size=23531&status=done&style=none&taskId=u5687061c-03cc-4e64-9487-abb14485dbf&title=&width=786)

#### 代码

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657979564530-5c6b6505-a5c0-4305-b969-763bcfb07d63.png#clientId=u5fdb570e-0421-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=324&id=u66f35bbf&name=image.png&originHeight=324&originWidth=339&originalType=binary&ratio=1&rotation=0&showTitle=false&size=14412&status=done&style=none&taskId=ucaece2a8-2530-4cd5-8a23-445a90ae8fc&title=&width=339)

首先创建 `springboot` `maven`项目

`pom.xml` 如下：（这里是 `maven pom` 项目，注意自己去创建一个新模块 导入 `dependencyManagement` 内的依赖）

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
        <module>spring-boot-nacos-config</module>
    </modules>

    <properties>
        <maven.compiler.source>11</maven.compiler.source>
        <maven.compiler.target>11</maven.compiler.target>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>com.alibaba.boot</groupId>
                <artifactId>nacos-config-spring-boot-starter</artifactId>
                <version>0.2.11</version>
            </dependency>
            <dependency>
                <groupId>com.alibaba.boot</groupId>
                <artifactId>nacos-discovery-spring-boot-starter</artifactId>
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
            <dependency>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>1.18.24</version>
                <scope>provided</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

</project>
```

`application.yml`：

```yaml
nacos:
  config:
    server-addr: 127.0.0.1:8848
    namespace: f4d95375-72ac-4197-9314-87b7fc0d0530
spring:
  application:
    name: nacos-config
server:
  port: 8080
```

> 这里需要注意，命名空间需要填入 ![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657979619178-80fc8222-74ac-4e59-be8c-b1f32f26c614.png#clientId=u5fdb570e-0421-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=120&id=ufd59f4d4&name=image.png&originHeight=120&originWidth=486&originalType=binary&ratio=1&rotation=0&showTitle=false&size=10866&status=done&style=none&taskId=u7e4d582a-6d24-401b-a2a1-efe822c5e92&title=&width=486)
> 而不是 `namespace: spring-boot` 



```kotlin
package com.zhazha.config;

import com.alibaba.nacos.spring.context.annotation.config.NacosPropertySource;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
@NacosPropertySource(dataId = "nacos-config.properties", groupId = "spring-boot-config", autoRefreshed = true)
public class NacosConfigApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(NacosConfigApplication.class, args);
	}
}

```

```kotlin
package com.zhazha.config.controller;

import com.alibaba.nacos.api.config.annotation.NacosValue;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;
import static org.springframework.web.bind.annotation.RequestMethod.GET;

@RestController
public class ConfigController {
	
	@NacosValue(value = "${useLocalCache:false}", autoRefreshed = true)
	private boolean useLocalCache;
	
	@RequestMapping(value = "/get", method = GET)
	@ResponseBody
	public boolean get() {
		return useLocalCache;
	}
	
}

```

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1657979682285-44fdee9d-ff91-44ab-9e03-e7f2f54e6e95.png#clientId=u5fdb570e-0421-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=133&id=ucddea16f&name=image.png&originHeight=133&originWidth=319&originalType=binary&ratio=1&rotation=0&showTitle=false&size=3873&status=done&style=none&taskId=u6edb55af-666b-4901-b3ac-342672aff44&title=&width=319)

成了

> 注意 `autoRefreshed = true` ，这样微服务才随时能感知 `nacos `配置的变化



### `nacos`服务发现

#### 服务提供端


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

    <artifactId>spring-boot-nacos-discovery-producer</artifactId>

    <properties>
        <maven.compiler.source>1.8</maven.compiler.source>
        <maven.compiler.target>1.8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.boot</groupId>
            <artifactId>nacos-discovery-spring-boot-starter</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>com.alibaba.spring</groupId>
                    <artifactId>spring-context-support</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>com.alibaba.spring</groupId>
            <artifactId>spring-context-support</artifactId>
            <version>1.0.11</version>
        </dependency>
        <dependency>
            <groupId>com.alibaba.boot</groupId>
            <artifactId>nacos-discovery-spring-boot-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
    </dependencies>

</project>
```

> 巨坑：`nacos `的 `springboot `包中的`spring-context-support`依赖不向前兼容，导致项目启动报错：
> `com.sun.proxy.$Proxy27 cannot be cast to class java.util.Map (com.sun.proxy.$Proxy27 is in unnamed module of loader 'app'; java.util.Map is in module java.base of loader 'bootstrap')`
> 看了下，就差了一个版本：`1.0.10` 人都傻了


`application.yml`

```yaml
spring:
  application:
    name: service-producer
nacos:
  discovery:
    server-addr: 127.0.0.1:8848
management:
  endpoints:
    web:
      exposure:
        include: *
```



```kotlin
package com.zhazha;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class NacosDiscoveryApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(NacosDiscoveryApplication.class, args);
	}
	
}

package com.zhazha.controller;

import com.alibaba.nacos.api.annotation.NacosInjected;
import com.alibaba.nacos.api.exception.NacosException;
import com.alibaba.nacos.api.naming.NamingService;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class RegisterController {
	
	@NacosInjected
	private NamingService namingService;
	
	@GetMapping("/register")
	public boolean getServiceName() throws NacosException {
		namingService.registerInstance("example", "127.0.0.1", 8080);
		return true;
	}
	
}
```


启动服务，访问 [http://127.0.0.1:8080/register](http://127.0.0.1:8080/register) 注册服务

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658060238125-6482ed7e-0e74-45e9-9f47-24c7aacc1858.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=252&id=uc35fd084&name=image.png&originHeight=252&originWidth=571&originalType=binary&ratio=1&rotation=0&showTitle=false&size=19797&status=done&style=none&taskId=ue840be54-8f66-4e35-91b3-90dabb727b0&title=&width=571)


#### 服务消费端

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

    <artifactId>spring-boot-nacos-dicovery-consumer</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.boot</groupId>
            <artifactId>nacos-discovery-spring-boot-starter</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>com.alibaba.spring</groupId>
                    <artifactId>spring-context-support</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <dependency>
            <groupId>com.alibaba.spring</groupId>
            <artifactId>spring-context-support</artifactId>
            <version>1.0.11</version>
        </dependency>
        <dependency>
            <groupId>com.alibaba.boot</groupId>
            <artifactId>nacos-discovery-spring-boot-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
    </dependencies>

</project>
```
```yaml
server:
  port: 8081
spring:
  application:
    name: service-consumer
nacos:
  discovery:
    server-addr: 127.0.0.1:8848
management:
  endpoints:
    web:
      exposure:
        include: *
```

```java
package com.zhazha.consumer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class NacosDiscoveryApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(NacosDiscoveryApplication.class, args);
	}
	
}

package com.zhazha.consumer.controller;

import com.alibaba.nacos.api.annotation.NacosInjected;
import com.alibaba.nacos.api.exception.NacosException;
import com.alibaba.nacos.api.naming.NamingService;
import com.alibaba.nacos.api.naming.pojo.Instance;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
public class DiscoveryController {
	
	@NacosInjected
	private NamingService namingService;
	
	@GetMapping(value = "/get")
	public List<Instance> get(@RequestParam String serviceName) throws NacosException {
		return namingService.getAllInstances(serviceName);
	}

}

```

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658060337952-b8bb5bf7-a7ff-49ad-a9ee-d8ea1d8d785c.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=502&id=u7dd5bff6&name=image.png&originHeight=502&originWidth=536&originalType=binary&ratio=1&rotation=0&showTitle=false&size=22651&status=done&style=none&taskId=u4cb0059c-76de-4746-839e-2c2e7cb573f&title=&width=536)

成功了

## 五、`springcloud` 整合 `nacos`

### 配置中心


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

    <artifactId>spring-cloud-nacos-config-center</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-config</artifactId>
        </dependency>
    </dependencies>

</project>
```
这里需要注意添加：`spring-cloud-starter-bootstrap`，这一点官网没说，给的例子也是较为低的 `spring-boot `版本，这点需要注意

`nacos `官方都说了 要用到 `bootstrap.yml `配置文件


新建 `bootstrap.yml `文件，填入下面代码：

```yaml
spring:
  application:
    name: nacos-config
  cloud:
    nacos:
      server-addr: 127.0.0.1:8848
      config:
        file-extension: properties
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
        group: spring-cloud-config
        username: nacos
        password: nacos
```

> `namespace `在这里能看到： ![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658058587263-6ff643f1-7304-415d-a496-7bf18dc1d7ce.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=91&id=u307507d4&name=image.png&originHeight=91&originWidth=533&originalType=binary&ratio=1&rotation=0&showTitle=false&size=9095&status=done&style=none&taskId=ud7362c95-ae0b-47e6-b587-245fa324147&title=&width=533)


在 `application.yml` 文件中填入代码：

```yaml
server:
  port: 8080
```

```java
package com.zhazha.config;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringCloudNacosConfigApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(SpringCloudNacosConfigApplication.class, args);
	}
	
}


package com.zhazha.config.controller;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.cloud.context.config.annotation.RefreshScope;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RefreshScope
public class ConfigController {
	
	@Value("${user.id:}")
	private String username;
	
	@Value("${user.password:}")
	private String password;
	
	@RequestMapping(value = "get")
	@ResponseBody
	public String getUser() {
		return String.format("username = %s, password = %s\n", username, password);
	}
	
}
```

> 这里只能使用`@Value`，如果使用`@NacosValue`注解，无效


![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658057479402-d0a11b9d-02a0-4680-ad57-1ff1ae89aff7.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=412&id=u9b3b31b3&name=image.png&originHeight=412&originWidth=1270&originalType=binary&ratio=1&rotation=0&showTitle=false&size=56457&status=done&style=none&taskId=u25f71235-a309-42ac-9f9e-efef6a6f7b6&title=&width=1270)

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658057507757-851f724b-8dd7-4049-a1ce-904a4221cf39.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=390&id=u4dc82259&name=image.png&originHeight=390&originWidth=615&originalType=binary&ratio=1&rotation=0&showTitle=false&size=18479&status=done&style=none&taskId=udb967d6f-f8c2-4e5f-9d2e-01b0e0d1819&title=&width=615)

> 这里需要注意：配置文件名必须是 `spring.application.name`+ `spring.profiles.active` + `.` + `spring.cloud.nacos.config.file-extension`
> 比如你的 `application`名字是 `zhazha`，然后 `active `写成 `dev`，最后`file-extension` 写上 `yaml` 或者 `properties `(目前只支持这两种)


然后你会发现不成功

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658057686369-1bd6ea43-a584-4e63-ae77-3f07f1b94dba.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=31&id=uca58d479&name=image.png&originHeight=31&originWidth=224&originalType=binary&ratio=1&rotation=0&showTitle=false&size=1589&status=done&style=none&taskId=ua0370378-a238-4aa6-a9b4-4502802d6a7&title=&width=224)

为什么？

> 如果你是新手可以直接搜索：“springcloud nacos 配置中心 坑”调整下时间，近期一年的搜索就会找到解决方法


问题很简单，`spring-boot `从 版本开始就将 `bootstrap.yml `剥离出去了，所以需要添加包

```xml
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-bootstrap</artifactId>
  </dependency>
```

这样 `bootstrap.yml `配置文件才会生效



重新启动，就可以了

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658057892949-73d15e61-324b-4261-bd4f-0ff135eec755.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=110&id=u50e185a5&name=image.png&originHeight=110&originWidth=329&originalType=binary&ratio=1&rotation=0&showTitle=false&size=5649&status=done&style=none&taskId=ua9a371cf-f6d3-4055-b5db-1f579cbdbd0&title=&width=329)

> 很多时候不要去嘲讽那些守旧的人，特别是`java8`程序员，他们吃过的盐比我们吃过的饭还多。哈哈哈


### `nacos`服务发现

#### 服务提供端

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

    <artifactId>spring-cloud-nacos-discovery-producer</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-bootstrap</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
        </dependency>
    </dependencies>

</project>
```

`application.yml` 

```yaml
server:
  port: 8080
```

`bootstrap.yml`

```yaml
spring:
  application:
    name: service-producer
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        username: nacos
        password: nacos
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
        group: spring-cloud
```


```java
package com.zhazha.producer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@EnableDiscoveryClient
@RestController
public class SpringCloudNacosProducerApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(SpringCloudNacosProducerApplication.class, args);
	}
	
	@GetMapping("get")
	public String sayHi(String name) {
		return "producer: " + name;
	}
	
}
```

启动项目后将会在这里看到：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658060461517-c9efd2f7-6aa3-4ed6-9674-9a3decbde38b.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=286&id=u4cfd777b&name=image.png&originHeight=286&originWidth=897&originalType=binary&ratio=1&rotation=0&showTitle=false&size=26573&status=done&style=none&taskId=u7f645a00-4f6e-49ed-88ed-75146e30069&title=&width=897)

可以访问：

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658060937406-d8cb495c-0ed0-4b85-80cb-f1b22c541a11.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=124&id=u8cf9a64b&name=image.png&originHeight=124&originWidth=393&originalType=binary&ratio=1&rotation=0&showTitle=false&size=5978&status=done&style=none&taskId=u5210e44f-f858-4405-ab67-e655dad26a0&title=&width=393)

#### 服务的消费端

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

    <artifactId>spring-cloud-nacos-discovery-consumer</artifactId>

    <properties>
        <maven.compiler.source>8</maven.compiler.source>
        <maven.compiler.target>8</maven.compiler.target>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-bootstrap</artifactId>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
        </dependency>
    </dependencies>

</project>
```

`application.yml`

```yaml
server:
  port: 8081
```

`bootstrap.yml` 

```yaml
spring:
  application:
    name: service-consumer
  cloud:
    nacos:
      discovery:
        server-addr: 127.0.0.1:8848
        username: nacos
        password: nacos
        namespace: edc7dbc5-31bb-4bb6-bbe7-b76e0828e918
        group: spring-cloud
```

```java
package com.zhazha.consumer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.client.discovery.EnableDiscoveryClient;
import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.web.client.RestTemplate;

@SpringBootApplication
@EnableDiscoveryClient
public class NacosConsumerApplication {
	
	@LoadBalanced
	@Bean
	public RestTemplate restTemplate() {
		return new RestTemplate();
	}
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(NacosConsumerApplication.class, args);
	}
	
}

package com.zhazha.consumer.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.client.RestTemplate;

@RestController
public class ConsumerController {
	
	private final RestTemplate restTemplate;
	
	@Autowired
	public ConsumerController(RestTemplate restTemplate) {
		this.restTemplate = restTemplate;
	}
	
	@GetMapping("consumer/{name}")
	public String consumer(@PathVariable String name) {
		return restTemplate.getForObject("http://localhost:8080/get?name={name}", String.class, name);
	}

}
```

![image.png](https://cdn.nlark.com/yuque/0/2022/png/22744322/1658061855728-b6f0f491-8edc-4581-a01a-afb434eb0a7a.png#clientId=u1a64d6cb-67a5-4&crop=0&crop=0&crop=1&crop=1&from=paste&height=118&id=u6d7eb89e&name=image.png&originHeight=118&originWidth=395&originalType=binary&ratio=1&rotation=0&showTitle=false&size=5872&status=done&style=none&taskId=u33f33163-a696-4e93-b5bf-00f7d716bd0&title=&width=395)


成功了

