---
title: "14SpringSecurity-图片认证"
date: 2022-11-20 09:50:50
categories: "springcloud"
tags: 
    - springsecurity
    - 认证
    - 登录
    - 角色
    - 源码分析
    - 过滤器
    - JPA
    - mybatis
    - 图片验证码
    - 多数据源
theme: nico
---

# 前言



源码地址: [springcloud_study_parent: 微服务学习 (gitee.com)](https://gitee.com/bangiao_admin/springcloud_study_parent)



# SpringSecurity认证过程

![SpringSecurity认证流程](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202321656.png)



## ProviderManager



`ProviderManager`是 `AuthenticationManager` 的一个重要实现类。在开始学习之前，我们先通过一幅图来了解一下`ProviderManager`和 `AuthenticationProvider`之间的关系，如图所示。

![image-20221118214618721](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182146884.png)



在`Spring Security` 中，由于系统可能同时支持多种不同的认证方式，例如同时支持**用户名/密码认证**、**`RememberMe`认证**、**手机号码动态认证等**，而不同的认证方式对应了不同的`AuthenticationProvider`，所以一个完整的认证流程可能由多个`AuthenticationProvider` 来提供。



多个`AuthenticationProvider`将组成一个列表，这个列表将由`ProviderManager` 代理。换句话说，在 `ProviderManager`中存在一个`AuthenticationProvider`列表，在`ProviderManager`中遍历列表中的每一个`AuthenticationProvider`去执行身份认证，最终得到认证结果。



`ProviderManager`本身也可以再配置一个`AuthenticationManager`作为 `parent`，这样当`ProviderManager` 认证失败之后，就可以进入到 `parent` 中再次进行认证。理论上来说，`ProviderManager` 的 `parent`可以是任意类型的 `AuthenticationManager`，但是通常都是由`ProviderManager`来扮演`parent`的角色，也就是`ProviderManager`是`ProviderManager` 的 `parent`。



`ProviderManager`本身也可以有多个，多个`ProviderManager`共用同一个`parent`，当存在多个过滤器链的时候非常有用。当存在多个过滤器链时，不同的路径可能对应不同的认证方式，但是不同路径可能又会同时存在一些共有的认证方式,这些共有的认证方式可以在`parent`中统一处理。



![image-20221118215136380](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182151449.png)

> 小白: "为什么会有`parent`?"
>
> 小黑: "说白了, 就是将通用功能和独特功能分开, `parent`就是通用功能, 大家都有的功能, 比如说话, 跑步, 而`parent`的`children`们, 都有自己独特的能力, 比如画画天赋, 散打天赋, 唱歌天赋等"

## AbstractAuthenticationProcessingFilter



作为`Spring Security`过滤器链中的一环，`AbstractAuthenticationProcessingFilter`可以用来处理任何提交给它的身份认证，下图描述了`AbstractAuthenticationProcessingFilter` 的工作流程。



![image-20221118215904270](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182159366.png)



`AbstractAuthenticationProcessingFilter`作为一个抽象类,如果使用用户名/密码的方式登录，那么它对应的实现类是`UsernamePasswordAuthenticationFilter`，构造出来的`Authentication`对象



则是`UseramePasswordAuthenticationToken`。至于`AuthenticationManager`，前面已经说过，一般情况下它的实现类就是`ProviderManager`，这里在 `ProviderManager` 中进行认证，认证成功就会进入认证成功的回调，否则进入认证失败的回调。因此，我们可以对上面的流程图再做进一步细化，如图下所示。

![image-20221118220020604](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182200692.png)

- 当用户提交登录请求时，`UsernamePasswordAuthenticationFilter`会从当前请求`HttpServletRequest`中提取出登录用户名/密码，然后创建出一个`UsernamePasswordAuthenticationToken`对象。
- `UsernamePasswordAuthenticationToken`对象将被传入`ProviderManager`中进行具体的认证操作。
- 如果认证失败，则`SecurityContextHolder`中相关信息将被清除，登录失败回调也会被调用。
- 如果认证成功，则会进行登录信息存储、`Session`并发处理、登录成功事件发布以及登录成功方法回调等操作。



> 过程大多都在图片流程中, 所以就不详细分析了



> 至此登录流程大致分析完毕



# 配置多数据源



## 是什么?



一个系统的数据来自多个数据源



> 通俗点讲就是, 查找用户数据时, 如果一个库中的`user`表没有找到, 那么就到另一个库中查找`user`表

## 思路



多数据源思路就是往下图的那个集合里挤更多的`AuthenticationProvider`对象



![image-20221118223143588](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182231660.png)



![image-20221118223428453](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182234540.png)



> 意味着我们可以通过 `new ProviderManager`的方式将我们的多数据源对象通过可变参数构造函数传递进去



而我们的`UserDetailsService`变量存储在这里:

![image-20221118224348581](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182243679.png)



![image-20221118224405531](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182244579.png)



![image-20221118224435027](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182244076.png)



> 这意味着, 我们传递给 `ProviderManager` 构造函数的参数对象时 `DaoAuthenticationProvider` 对象, 该对象需要调用 `setUserDetailsService` 方法将我们自定义实现的多数据源 `UserDetailsService`传递进去



大概代码:

![image-20221119091131149](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211190911588.png)



这样在执行的时候, `ProviderManager` 在`getProviders()`的时候就会拿到我们自定义的两个`UserDetailsService`, 都会去调用`loadUserByUsername`函数



而`mybatis`多数据源思路也非常简单



借助 `MapperScan` 注解的`sqlSessionFactoryRef`属性就可以了



我们知道 `mybatis` 的源码和`hibernate`很像, 都是借助 `sessionFactory` 定义拿取 `session`, 而`Mybatis`拿取 `session`的类就叫做 `SqlSessionFactory`, 而这个类需要配置 `DataSource`, 不同的`DataSource`就有不同的数据源



所以思路就很简单了



1. 在 `application.properties` 中配置两个 `DataSource`

```properties
########################## 主数据源 ##################################
spring.datasource.primary.jdbc-url=jdbc:mysql://127.0.0.1:3306/demo1?characterEncoding=utf-8&serverTimezone=GMT%2B8
spring.datasource.primary.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.primary.username=root
spring.datasource.primary.password=123456

########################## 第二个数据源 ###############################
spring.datasource.datasource2.jdbc-url=jdbc:mysql://127.0.0.1:3306/demo2?characterEncoding=utf-8&serverTimezone=GMT%2B8
spring.datasource.datasource2.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.datasource2.username=root
spring.datasource.datasource2.password=123456
```

2. 接着`MapperScan`扫描两个包



```java
@MapperScan(basePackages = {"com.wdbyte.mapper.primary"}, sqlSessionFactoryRef = "sqlSessionFactory")
```

```java
@MapperScan(basePackages = {"com.wdbyte.mapper.datasource2"}, sqlSessionFactoryRef = "sqlSessionFactory2")
```



3. 配置两个`sqlSessionFactory`

```java
@Bean(name = "dataSource")
@ConfigurationProperties(prefix = "spring.datasource.primary")
@Primary
public DataSource dataSource() {
    return DataSourceBuilder.create().build();
}

@Bean(name = "sqlSessionFactory")
@Primary
public SqlSessionFactory sqlSessionFactory(@Qualifier("dataSource") DataSource dataSource) throws Exception {
    SqlSessionFactoryBean bean = new SqlSessionFactoryBean();
    bean.setDataSource(dataSource);
    bean.setMapperLocations(new PathMatchingResourcePatternResolver().getResources("classpath:mapper/*.xml"));
    return bean.getObject();
}
```



```java
@Bean(name = "dataSource2")
@ConfigurationProperties(prefix = "spring.datasource.datasource2")
public DataSource dataSource() {
    return DataSourceBuilder.create().build();
}

@Bean(name = "sqlSessionFactory2")
public SqlSessionFactory sqlSessionFactory(@Qualifier("dataSource2") DataSource dataSource) throws Exception {
    SqlSessionFactoryBean bean = new SqlSessionFactoryBean();
    bean.setDataSource(dataSource);
    bean.setMapperLocations(new PathMatchingResourcePatternResolver().getResources("classpath:mapper/*.xml"));
    return bean.getObject();
}
```



这样, 我们调用不同包的`Mapper`接口, 就意味着不同的`sqlSessionFactory`和数据源



# 添加登录验证码

## 思路



图片验证码的思路也非常简单。

首先后端需要返回一张图片给前端，那也就意味着后端需要生成一个字符串，这个字符串将被制造为一张图片传递给前端。然后后端需要保存字符串在内存的任何位置都可以，只要有一个地方保存就可以了，一般保存在`session`中。

所以后端需要添加一个`controller`。让前端添加我们的`controller`的地址。

前端用户输入图片生成的验证码传递给后端后, 我们的拦截器需要把这个图片验证码给拦截下来，然后进行一次比较。

如果比较成功的话才可以进行后面的认证，如果比较失败就直接把请求拦截下来。

所以图片验证的过滤器必须在用户名密码认证之前执行。

通过我们对用户密码认证的源码分析，我们发现用户密码认证是在`UsernamePasswordAuthenticationFilter`类中完成的。



> 小白: "我看你的意思好像是说只能用过滤器吗？"
>
> 小黑: "过滤器是一种方案，其实还可以用认证器。甚至你还可以重写`UsernamePasswordAuthenticationFilter`类, 但是这样子的话会比较麻烦一点，你需要重写更多的东西。"

## 添加图片验证码的目的是什么?



**1、为了防止机器冒充人类做暴力破解：**暴力破解想想就恐怖，这关系每个用户的网络安全，现在很多网站、APP都绑定用户的银行账户，有很多内容还涉及到个人隐私，如果被不法分子暴力破解，那损失可就大了。

**2、防止大规模在线注册滥用服务：**很多机友肯定都很讨厌那些恶意注册灌水的，满满一屏全是恶意评论和广告，瞬间没有好心情；

**3、防止滥用在线批量化操作：**比如在投票的时候，有些恶意刷票软件就可以实现批量化投票功能，想想自己辛苦拉票，人家一键就搞定？

**4、防止自动发布：**比如早些年黑客们写一串代码就肆无忌惮地朝网络上倾倒大量的、无意义的僵尸信息，垃圾邮件、垃圾广告、垃圾评论到处乱飞。污染了网络环境的同时，更有甚者被广告诈骗。

**5、防止信息被大量采集聚合：**互联网时代，最有价值的就是内容生产，精心创作的原创文章，一秒被爬取？肝颤啊。



## 有什么方案?



`SpringSecurity`下存在两种方案:

- 基于过滤器
- 基于认证`Provider`



## 添加图片验证码思路



思路大体上很简单



1. 我们需要随机生成一个字符串
2. 将字符串保存在某个介质(`session`)用于后续和客户输入的验证码进行匹配
3. 随机的字符串转化成特定的图片
4. `SpringMVC`响应图片类型给前端



使用google的图片验证码生成工具:

```xml
<dependency>
    <groupId>com.github.penggle</groupId>
    <artifactId>kaptcha</artifactId>
    <version>2.3.2</version>
    <exclusions>
        <exclusion>
            <artifactId>javax.servlet-api</artifactId>
            <groupId>javax.servlet</groupId>
        </exclusion>
    </exclusions>
</dependency>
```



配置图片格式样式:

```java
@Configuration
public class KaptchaConfig {
    @Bean
    public DefaultKaptcha captchaProducer() {
        Properties properties = new Properties();
        properties.put("kaptcha.border", "no");
        properties.put("kaptcha.textproducer.char.length","4");
        properties.put("kaptcha.image.height","50");
        properties.put("kaptcha.image.width","150");
        properties.put("kaptcha.obscurificator.impl","com.google.code.kaptcha.impl.ShadowGimpy");
        properties.put("kaptcha.textproducer.font.color","black");
        properties.put("kaptcha.textproducer.font.size","40");
        properties.put("kaptcha.noise.impl","com.google.code.kaptcha.impl.NoNoise");
        //properties.put("kaptcha.noise.impl","com.google.code.kaptcha.impl.DefaultNoise");
        properties.put("kaptcha.textproducer.char.string","acdefhkmnprtwxy2345678");
        DefaultKaptcha kaptcha = new DefaultKaptcha();
        kaptcha.setConfig(new Config(properties));
        return kaptcha;
    }
}
```



图片路径:

```java
@RestController
@Slf4j
public class VerifyCodeController {

    @Resource
    private DefaultKaptcha producer;

   @GetMapping("/verify-code")
   public void getVerifyCode(HttpServletResponse response, HttpSession session) throws Exception {
       // 响应类型
        response.setContentType("image/jpeg");
       // 生成验证码
        String text = producer.createText();
       // 存储验证码
        session.setAttribute("verify_code", text);
       // 验证码生成为图片
        BufferedImage image = producer.createImage(text);
       // 响应给前端
        try (ServletOutputStream outputStream = response.getOutputStream()) {
            ImageIO.write(image, "jpeg", outputStream);
        }
    }

}
```



前端图片元素:

```html
<input type="text" name="code" id="code"><img src="/verify-code" alt="验证码">
```



## 基于过滤器



### 思路



> 小黑: "嗯，这种时候是基于重写`UsernamePasswordAuthenticationFilter`过滤器的方法。"



要如何整合到 `SpringSecurity` 上面进行验证呢?



非常简单, 根据上面我们分析的流程图



可以发现如图所示的流程比较合适添加我们的验证逻辑

![image-20221119130907349](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211191309926.png)

我们要继承这个`UsernamePasswordAuthenticationFilter`类, 给继承的类实现验证图片验证码的功能, 然后再去调用父类的`UsernamePasswordAuthenticationFilter`就行

```java
public class VerifyCodeFilter extends UsernamePasswordAuthenticationFilter {
    
    @Override
    public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) throws AuthenticationException {
        // 需要是 POST 请求
        if (!request.getMethod().equals("POST")) {
            throw new AuthenticationServiceException(
                    "Authentication method not supported: " + request.getMethod());
        }
        // 获得请求验证码值
        String code = request.getParameter("code");
        HttpSession session = request.getSession();
        // 获得 session 中的 验证码值
        String sessionVerifyCode = (String) session.getAttribute("verify_code");
        if (StringUtils.isEmpty(code)){
            throw new AuthenticationServiceException("验证码不能为空!");
        }
        if(StringUtils.isEmpty(sessionVerifyCode)){
            throw new AuthenticationServiceException("请重新申请验证码!");
        }
        if (!sessionVerifyCode.equalsIgnoreCase(code)) {
            throw new AuthenticationServiceException("验证码错误!");
        }

        // 验证码验证成功，清除 session 中的验证码
        session.removeAttribute("verify_code");
        // 验证码验证成功，走原本父类认证逻辑
        return super.attemptAuthentication(request, response);
    }

}
```



这种实现`UsernamePasswordAuthenticationFilter`的方法比较麻烦, 需要很多额外步骤

![image-20221119153232201](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211191532273.png)

> 小白: "这就是重写，带来的代价么? 还行，问题不大。"

![image-20221119153257976](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211191532058.png)



![image-20221119153314033](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211191533090.png)





> 小白: "这种方法的话还是需要注意一下的，要写的东西也比较多，还有没有更简单的方法呢？"

#### 方案



我们**只要保证我们自定义的过滤器在`UsernamePasswordAuthenticationFilter`过滤器之前执行**就行了



### 步骤

1. 导入依赖
2. 自定义过滤器
3. 把过滤器加入到Spring容器
4. 把过滤器放在`UsernamePasswordAuthenticationFilter`之前执行

#### 导入依赖



```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>provided</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>provided</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jdbc</artifactId>
</dependency>
<dependency>
    <groupId>org.mybatis.spring.boot</groupId>
    <artifactId>mybatis-spring-boot-starter</artifactId>
</dependency>
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid-spring-boot-starter</artifactId>
    <version>1.2.15</version>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
    <version>1.4.5</version>
</dependency>
<!--验证码生成器-->
<dependency>
    <groupId>com.github.penggle</groupId>
    <artifactId>kaptcha</artifactId>
    <version>2.3.2</version>
    <exclusions>
        <exclusion>
            <artifactId>javax.servlet-api</artifactId>
            <groupId>javax.servlet</groupId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.apache.commons</groupId>
    <artifactId>commons-lang3</artifactId>
</dependency>
```

> 记得这里需要导入`thymeleaf`, 如果你没有使用JSON作为Controller响应结果的话



```yaml
server:
  port: 8080
spring:
  application:
    name: mybatis-spring-security
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: 123456
    url: jdbc:mysql://127.0.0.1:3306/spring_security?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC
    type: com.alibaba.druid.pool.DruidDataSource
  security:
    user:
      name: user
      password: 123456
  thymeleaf:
    cache: false
    mode: html
    prefix: classpath:/templates/
    suffix: .html
    enabled: true
```



#### 自定义过滤器



> 小黑: "这里重写`OncePerRequestFilter`过滤器接口的话，意味着每一次请求都会调用到我们重写的`ValidateCodeFilter`过滤器。"

```java
/**
 * 使用 OncePerRequestFilter 的方式
 */
public class ValidateCodeFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain) throws ServletException, IOException {
        // 注意这里有定死的代码, 不合理, 生产环境需要优化
        if (StringUtils.startsWithIgnoreCase("/login", request.getRequestURI()) && StringUtils.startsWithIgnoreCase(request.getMethod(), "post")) {
            validateCode(request);
        }
        filterChain.doFilter(request, response);
    }

    private void validateCode(HttpServletRequest request) {
        HttpSession session = request.getSession();
        // 获取保存在session中的code
        String verifyCode = (String) session.getAttribute("verify_code");
        if (StringUtils.isBlank(verifyCode)) {
            throw new ValidateCodeException("请重新申请验证码!");
        }
        // 拿到前端的 code
        String code = request.getParameter("code");
        if (StringUtils.isBlank(code)) {
            throw new ValidateCodeException("验证码不能为空!");
        }
        // 对比
        if (!StringUtils.equalsIgnoreCase(code, verifyCode)) {
            throw new AuthenticationServiceException("验证码错误!");
        }
        // 删除掉 session 中的 verify_code
        session.removeAttribute("verify_code");
    }
}

```



#### 把过滤器加入到Spring容器



```java
@Bean
public ValidateCodeFilter validateCodeFilter() {
    return new ValidateCodeFilter();
}
```



#### 把过滤器放在`UsernamePasswordAuthenticationFilter`之前执行



```java
@Bean
SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
    return httpSecurity
            .addFilterBefore(validateCodeFilter(), UsernamePasswordAuthenticationFilter.class)
            .authorizeHttpRequests()
            .antMatchers("/verify-code",
                    "/css/**",
                    "/images/**",
                    "/js/**")
            .permitAll()
            .anyRequest()
            .authenticated()
            .and()
            .formLogin()
            .loginPage("/login")
            .loginProcessingUrl("/login")
            .defaultSuccessUrl("/index", true)
            .permitAll()
            .and()
            .csrf()
            .disable()
            .build();
}
```



> 核心代码: `httpSecurity.addFilterBefore`



> 小白: "这里是不是一定要重写`OncePerRequestFilter`接口呢?"
>
> 小黑: "不需要，只要是接口就可以了。比如: `Filter`, 你只需要将自定义过滤器放在认证之前的那个过滤器前调用就行了。"

## 基于认证器



### 思路



认证器的思路也非常简单，只要找到认证用户名和密码认证器, 并重写该认证器, 然后在认证器中判断图片验证码是否相等，如果相等的话通过super关键是调用父类认证器的认证方法。



还是回到开头的那张图片

![image-20221120124955970](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211201249447.png)

核心验证代码的过程在这里

也就是

![image-20221120125023550](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211201250658.png)



这个抽象类的一个方法, 但实际上是旁边继承了该抽象方法的类在执行的过程中调用了`additionalAuthenticationChecks`函数



![image-20221120125300264](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211201253387.png)



> 为什么要找`retrieveUser`函数之前的函数呢? 因为`retrieveUser`这个函数查询了数据库, 数据库的资源是有限的, 验证码的一个作用是防止机器, 外挂等直接访问我们的数据库



![image-20221120125400797](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211201254955.png)



最终我们找到了上面的方法





### 步骤



1. 重写目标类和方法
2. 添加到Spring Security调用流程中

#### 重写目标类和方法

```java
public class VerifyCodeAuthenticationProvider extends DaoAuthenticationProvider {
	@Override
	public Authentication authenticate(Authentication authentication) throws AuthenticationException {
		HttpServletRequest req = ((ServletRequestAttributes) Objects.requireNonNull(RequestContextHolder.getRequestAttributes())).getRequest();
		// 获得请求验证码值
		String code = req.getParameter("code");
		if (StringUtils.isBlank(code)) {
			throw new ValidateCodeException("验证码不能为空!");
		}
		// 获得 session 中的 验证码值
		HttpSession session = req.getSession();
		String verifyCode = (String) session.getAttribute("verify_code");
		if(StringUtils.isBlank(verifyCode)){
			throw new ValidateCodeException("请重新申请验证码!");
		}
		if (StringUtils.equalsIgnoreCase(code, verifyCode)) {
			throw new ValidateCodeException("验证码错误!");
		}
		// 验证码验证成功，清除 session 中的验证码
		session.removeAttribute("verify_code");
		// 验证码验证成功，走原本父类认证逻辑
		return super.authenticate(authentication);
	}
}
```





#### 添加到Spring Security调用流程中



```java
@Configuration
public class SecurityConfig {
   
   @Bean
   PasswordEncoder passwordEncoder() {
      // 由于我数据库中有很多种加密算法, 所以使用了PasswordEncoderFactories
      // 正常情况只需要 return new BCryptPasswordEncoder() 密码验证器
      return PasswordEncoderFactories.createDelegatingPasswordEncoder();
   }
   
   @Bean
   protected UserDetailsService userDetailsService() {
      // 这里从数据库中获取 user 账户和密码等
      return new MybatisUserDetailsService();
   }
   
   @Bean
   AuthenticationProvider verifyCodeAuthenticationProvider() {
      VerifyCodeAuthenticationProvider provider = new VerifyCodeAuthenticationProvider();
      // provider 需要密码验证
      provider.setPasswordEncoder(passwordEncoder());
      // provider 需要从数据库获取用户信息的类
      provider.setUserDetailsService(userDetailsService());
      return provider;
   }
   
   @Bean
   public AuthenticationManager authenticationManagerBean() throws Exception {
      // 将 provider 添加到 Manager
      return new ProviderManager(verifyCodeAuthenticationProvider());
   }
   
   @Bean
   SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
      return httpSecurity
            .authorizeHttpRequests()
            .antMatchers("/verify-code", "/css/**", "/images/**", "/js/**")
            .permitAll()
            .anyRequest()
            .authenticated()
            .and()
            .formLogin()
            .loginPage("/login")
            .loginProcessingUrl("/login")
            .defaultSuccessUrl("/index", true)
            .permitAll()
            .and()
            .csrf()
            .disable()
            .build();
   }
   
}
```



> 添加图片验证码章节参考自: https://juejin.cn/post/7165499171556818981
>
> ![image-20221120155137244](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211201551358.png)
>
> 源码看这两个部分: ![image-20221120155259071](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211201552248.png)







至此认证流程的分析和相关功能基本完成



## 基于认证器和`WebAuthenticationDetails`



在认证器思路中, 我们发现这样一段代码很是突兀

![image-20221127171537751](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211271715934.png)

跟中途插入似的



### 主要思路



> 小白: "那新的思路是什么呢？"
>
> 小黑: "借助下面这个类实现新的图片验证码思路"



![image-20221127155544274](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211271555483.png)



> 小白: "那要怎么做呢？"
>
> 小黑: "我把具体步骤分为两个"
>
> 小黑: "第1步是自定义我们的认证扩展信息类在里面读取用户图片的code和session中的code"
>
> 小黑: "第2步是将我们扩展的类加入到spring security中。保证每次请求都会将值存放到我们自定义的对象"
>
> 小黑: "我们只需要继承`WebAuthenticationDetails`类。然后将这个类加入到`WebAuthenticationDetailsSource`中。"



```java
@Getter
@Setter
@EqualsAndHashCode(callSuper = true)
public class MyWebAuthenticationDetails extends WebAuthenticationDetails {
	
	private String verifyCode;
	private String sessionCode;
	
	public MyWebAuthenticationDetails(HttpServletRequest request) {
		super(request);
		HttpSession session = request.getSession();
		verifyCode = request.getParameter(Contants.VERIFY_CODE);
		sessionCode = (String) session.getAttribute(Contants.VERIFY_CODE);
	}
}
```

> 小黑: "前端用户将图片验证码输入添加到请求中，我们后端只要从请求中读出图片验证码就行了。"

```java
public class MyWebAuthenticationDetailsSource extends WebAuthenticationDetailsSource {
   
   @Override
   public WebAuthenticationDetails buildDetails(HttpServletRequest context) {
      return new MyWebAuthenticationDetails(context);
   }
}
```



> 小白: "那要怎么加入到spring security中？"



```java
httpSecurity.formLogin()
      .authenticationDetailsSource(new MyWebAuthenticationDetailsSource())
```

> 小黑: "像上面这么做就行了。"
>
> 小白: "'工具'造好了，那你要在实际认证过程中要怎么去用？或者说是怎么去获取这个额外的对象呢？"
>
> 小黑: "直接`Authentication.getDetails`就能拿到用户输入的验证码。"
>
> 小白: "那现在要怎么用在认证的流程中呢？"
>
> 小黑: "方法是自定义认证器"

```java
public class VerifyCodeAuthenticationProvider extends DaoAuthenticationProvider {
   
   @Override
   public Authentication authenticate(Authentication authentication) throws AuthenticationException {
      MyWebAuthenticationDetails authenticationDetails = (MyWebAuthenticationDetails) authentication.getDetails();
      String sessionCode = authenticationDetails.getSessionCode();
      if (StrUtil.isBlank(sessionCode)) {
         throw new ValidateCodeException("请重新申请验证码!");
      }
      String verifyCode = authenticationDetails.getVerifyCode();
      if (StrUtil.isBlank(verifyCode) || !StrUtil.equalsIgnoreCase(verifyCode, sessionCode)) {
         throw new ValidateCodeException("验证码错误");
      }
      return super.authenticate(authentication);
   }
}
```

> 小白: "认证器要怎么加入到spring security中？"

```java
/**
 * 这里必须是 Bean, 需要是全局单例
 * @return
 * @throws Exception
 */
@Bean
public VerifyCodeAuthenticationProvider authenticationProvider() throws Exception {
   VerifyCodeAuthenticationProvider provider = new VerifyCodeAuthenticationProvider();
   provider.setUserDetailsService(inMemoryUserDetailsManager());
   provider.setPasswordEncoder(passwordEncoder());
   return provider;
}

@Bean
public AuthenticationManager authenticationManager(HttpSecurity httpSecurity) throws Exception {
   AuthenticationManagerBuilder authenticationManagerBuilder = httpSecurity.getSharedObject(AuthenticationManagerBuilder.class);
   authenticationManagerBuilder.authenticationProvider(authenticationProvider());
   return authenticationManagerBuilder.build();
}
```

> 小黑: "我们可以借助`HttpSecurity`, 读取`AuthenticationManagerBuilder`对象, 然后将认证器加入到上下文中"
>
> 小黑: "其实还有很多别的方法，比如说定义这个`Bean`(`ProviderManager`)添加我们的认证器。"