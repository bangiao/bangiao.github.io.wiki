---
title: "17SpringSecurity-记住我"
date: 2022-11-25 15:51:17
categories: "springcloud"
tags: 
    - springsecurity
    - 认证
    - 登录
    - 源码分析
    - 过滤器
    - 记住我
    - 持久化令牌
theme: nico
---





# RememberMe



## 基础



### 是什么?(为什么?)



**Remember Me** 即记住我，常用于 Web 应用的登录页目的是让用户选择是否记住用户的登录状态。当用户选择了 Remember Me 选项，则在有效期内若用户重新访问同一个 Web 应用，那么用户可以直接登录到系统中，而无需重新执行登录操作。



> Remember Me是一种服务器行为, 由服务器记录信息

#### 小白方案

> 小黑: "小白我考考你, 如果让你设计`rememberMe`功能，你要怎么设计？"
>
> 小白: "让我设计的话我会将 `session`中的内容读写出来存放到数据库中或者是第三方缓存中，这样即使微服务重启或者用户关闭浏览器等, 就会第一时间读取到这些数据。"
>
> 小白: "所以我需要在`session`中没有我们的用户信息时，先判断一下我们存储的数据库是否存在用户信息，然后再考虑是否实施用户登录行为。"
>
> 小黑: "这我就有话说了"



#### 初次登录

> 小黑: 你说的流程大体都对，但实际上还是有一些问题的。
>
> - 第1点，你的session的内容太多了，其实只需要存储一些必须的东西，就是比如说用户名, 用户状态等。如果你session中的所有内容都拷贝并保存在数据库的话，会导致资源的浪费，毕竟用户很多。
>
> - 第2点, 我们对存储的数据也是有要求的，存储的数据必须保证它是唯一的。存储的数据还需要一些日期。因为可能会有同名用户多次登录的情况。而且是在不同的设备上。
> - 第3点，如果用户在跨设备上使用的话，那么那么你这台设备就必须要有一个唯一匹配的数据。比如你的账户小明在a电脑上登录了，现在你去网吧，电脑上也登录了小明这个用户，那你怎么判断是在电脑A上登录还是在网吧电脑上登录的呢？所以在电脑上还是需要存放一些唯一标识的，这就跟上面第2点对上了。
>
> 小白: "那spring security要怎么实现这些呢？"
>
> 小黑: "首先spring security要有一个配置，这个配置去启动，remember-me操作。"

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
   return httpSecurity.rememberMe()
}
```

> 小黑: "这样前端就可以在表单上加上一个`key value`操作。`key = 'remember-me', value = 'on/off'`"
>
> 小黑: "后端接收到这个表单之后。去判断前端用户是否勾选了`remember me`操作。收到后端，收到前端的remember-me操作之后，将会创建两个属性: `series`和`token`"

![image-20221126104309912](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261043010.png)

```java
PersistentRememberMeToken persistentToken = new PersistentRememberMeToken(username, generateSeriesData(),
      generateTokenData(), new Date());
```

> 小黑: "上面的两个`generate`函数就是生成的两个那两个属性。里面的实践方法其实很简单，就是两个UUID, 然后通过 Base64 加密了下"
>
> 小白: "那为什么要配置两个这样的属性呢？有什么作用？"
>
> 小黑: "`token`表示一个会话。 `series`是表示用户用用户名和密码登录。这样设计的好处是可以多电脑登录。"
>
> 小白: "那你继续讲。"
>
> 小黑: "后端会将生成的两个属性和用户名，还有最后登录的时间一起保存到数据库中。"

```java
public class PersistentRememberMeToken {

   private final String username;

   private final String series;

   private final String tokenValue;

   private final Date date;
}
```

> 小黑: "但是需要注意的是，本次登录其实使用的是用你密码方式登录，而不是remember me方式登录，所以存在一个问题，就是后面如果有一些URL，它配置为只有remember me才能访问的话"
>
> 小黑: "因为我们使用的是用户名密码登录，所以无法访问。如果浏览器被关闭之后，然后再次打开此时，在访问remember me的URL才可以访问，因为用户关闭浏览器和重新打开浏览器，这一过程其实是会话的关闭和开启。此时才算remember-me方式登录。"



#### 如何维持remember-me登录?



> 小白: "那现在有个问题了，你竟然把数据保存在了数据库中，那我下次把会话关闭，然后重新打开。怎么判断我还是自动登录呢？"
>
> 小黑: "你要注意一点，spring security它是一个过滤器集合，也就是它是管理一个过滤器的。所以记住我这项功能，它也是一个过滤器。所以我们只要保证这个过滤器，跳转到自动登录页面之前，判断一下到底是不是自动登录方式登录的系统就可以了。"
>
> 小白: "具体要怎么操作呢？"
>
> 小黑: "你要记住，每一个浏览器在访问。服务器的时候都会有cookie和session, 如果你是以记住我方式，登录过我们的系统，那么你在cookie中就一定会保存相关的标识。"
>
> 小黑: " Cookie里面存储的是两个属性的加密。中间使用`:`进行分割。"
>
> 小黑: "此时你只需要将cookie中存储的信息发送给后端，后端会解析出相关的属性，这两个属性就是前面我们已经讲过的`token`和`series`是属性。现在拿着这两个属性去数据库中读取相关的自动登录信息。如果从数据库中读取到相关的信息。那么它就不会跳转到登录页面，而是继续访问我们的网页。"
>
> 小白: "等等, 那前面讲过的spring security上下文`SecurityContextHolder`呢？他应该是保存在`session`中吧。 `Session`, 噢，对噢，它保存在`session`中。没事了没事了"
>
> 小黑: "你这么说的话那是错的，其实他在启动的时候会去数据库中读取你保存的信息。"

![image-20221223003245206](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251644438.png)

![image-20221223003515354](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251644439.png)

> 小黑: "读写完之后他会带着上面的`username`去读取`users表`。"

![image-20221223003412187](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251644440.png)

![image-20221223003619702](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251644441.png)

> 小黑: "上面还做了一些判断，首先你拿出了这些数据的时候，他会首先判断token，等判断完token之后再继续判断是否过期，这个时间定在两周，如果超过两周它就过期了。"

![image-20221223003743490](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251644442.png)

> 小黑: "在最后的返回地方就拿着username去user表里面去查。等到查询出来之后呢，存储到新创建的`SecurityContextHolder`上下文。"
>
> 小白: "哦，那微服务重启的话也是直接从这里拿了，所以 Spring security的上下文其实是没什么问题的。"
>
> 小黑: "对的情况就是这么个情况。这里还有一个地方值得关注。"

![image-20221223004206466](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251644443.png)

> 小黑: "看到没`token`更新了，但是`series`没更新。这也印证了前面的那个那句话，`token`会跟随着绘画的创建而创建，所以每次有一个新的会话的话，那么就会有一个新的`token`，但是`series`只会有一个。除非你用用户名和密码重新登录了一次。"



#### 总结

> 小白: "那我最后再做一个总结吧。记住我操作的话，他需要spring security手动开启，开启之后前端还要加上key value为remember me的存在。如果前端remember me的值为on, 他就会将这些数据存储在数据库(存储在数据库的过程，需要程序员去自定义实现它。)。这是第1次登录时勾选remember me的过程。"

```java
@Bean
public JdbcTokenRepositoryImpl tokenRepository() {
   JdbcTokenRepositoryImpl tokenRepository = new JdbcTokenRepositoryImpl();
   // 是否让 JdbcTokenRepositoryImpl 类创建表结构
   tokenRepository.setCreateTableOnStartup(false);
   // 设置数据源
   tokenRepository.setDataSource(dataSource);
   return tokenRepository;
}
```

```java
httpSecurity.rememberMe() // 启动rememberMe功能
            .tokenRepository(tokenRepository()) // 添加到 rememberMe 中
```

> 小白: "如果会话被销毁。也就是说浏览器被关闭。那么在下次打开浏览器访问我们的网站时。 Remember me的过滤器会拦截请求。并从数据库中读取先前保存的remember me对象的数据。如果该数据不存在那么走重新认证的过程，也就是跳转的登录页面让用户输入用名和密码重新登录。如果从数据库中查询到remember me对象的话。那么将从中创建一个新的`token`属性。并且在将该对象的`username`内读取出来。用于查询数据库中的`users`对象。将该查询出来的对象存放到一个新创建的`SecurityContextHolder`上下文。完毕。"

### 怎么做?(quick start)



```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>cn.hutool</groupId>
        <artifactId>hutool-all</artifactId>
        <version>5.8.9</version>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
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
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
    </dependency>
</dependencies>
```



```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class RememberApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(RememberApplication.class, args);
	}
	
}

import lombok.extern.slf4j.Slf4j;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@Slf4j
public class IndexController {
	
	@GetMapping("hello")
	public String hello() {
		return "hello";
	}
	
}

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.crypto.factory.PasswordEncoderFactories;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {
	
	@Bean
	public PasswordEncoder passwordEncoder() {
		return PasswordEncoderFactories.createDelegatingPasswordEncoder();
	}
	
	@Bean
	public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
		return httpSecurity
				.authorizeRequests()
				.anyRequest()
				.authenticated()
				.and()
				.formLogin()
				.permitAll()
				.and()
				.rememberMe()
				.key("zhazha")
				.and()
				.csrf()
				.disable()
				.build();
	}
	
}
```

![image-20221126100118915](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261001817.png)

![image-20221126104309912](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261043010.png)



![image-20221126111717047](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261117133.png)



以后用户拿着如上图所示的`remember-me`的值跟服务器进行用户身份校验



> 存在安全隐患



#### 底层都做了什么?



我分为两个部分:

1. `rememberme`服务创建和保存`cookie`的过程
2. 触发`cookie rememberme`机制



##### 创建和保存的过程



- 流程



![记住我在自动登录时的源码分析](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211271130581.png)



仔细分析过程, 可以发现, `rememberme` 的属性应该会在`SpringSecurity`的登录的账户和密码验证通过之后才会配置的功能

![image-20221126171218557](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261712755.png)



但是在这里没有关键的代码

![image-20221126171415965](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261714060.png)

那么关键代码可能在

- 这个函数内部
- 这个函数返回之后



为了确定这个问题, 我们回到前面总结的流程



![image-20221126200406409](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262004522.png)



那张流程图的左下角部分, 就能看到该功能



可以看到持有该属性的类:

![image-20221126195649073](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261956167.png)



在这个类

```java
org.springframework.security.web.authentication.AbstractAuthenticationProcessingFilter#successfulAuthentication
```

![image-20221126200517948](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262005060.png)



进入函数之后, 可以看到我们配置的Bean:

![image-20221126201228065](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262012179.png)



也就是这个类:

![image-20221126201253840](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262012035.png)



`createNewToken`这个函数将前面我们配置好的数据

![image-20221126201802150](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262018241.png)

插入到数据库中



`insert into persistent_logins (username, series, token, last_used) values(?,?,?,?)`



接着将内容存储到Cookie中

```java
addCookie(persistentToken, request, response);
```



```java
protected void setCookie(String[] tokens, int maxAge, HttpServletRequest request, HttpServletResponse response) {
   // (1)
   String cookieValue = encodeCookie(tokens);
   // 创建 cookie
   Cookie cookie = new Cookie(this.cookieName, cookieValue);
   // 设置cookie生命周期, 按秒计算, 默认设置1209600秒也就是 15 天
   cookie.setMaxAge(maxAge);
   // 设置 cookie有效的路径, 这里默认设置为 "/" 表示 cookie对所有路径有效
   cookie.setPath(getCookiePath(request));
   if (this.cookieDomain != null) {
      // 设置 cookie 的域名, 在特定域名下才能够设置 cookie
      // 默认情况为当前域名, 而域名的设置智能设置当前域名或者当前域名的父级域名
      cookie.setDomain(this.cookieDomain);
   }
   if (maxAge < 1) {
      // 设置不同的规范
      cookie.setVersion(1);
   }
   cookie.setSecure((this.useSecureCookie != null) ? this.useSecureCookie : request.isSecure());
   // 保证 cookie 在 client 端是隐藏的, JavaScript无法获取 cookie信息, 防止xss攻击
   cookie.setHttpOnly(true);
   // cookie 添加到响应
   response.addCookie(cookie);
}
```



(1)在这里将两个字符串整合在一起

![image-20221126203745786](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262037887.png)



整合成: `dsXPNHvfIOuOG%2FiwlnSaCg%3D%3D:4oZ%2Bf0ExQi1lPwmkSW6N5A%3D%3D`

接着借助`Base64.getEncoder().encode`函数编码成: `ZHNYUE5IdmZJT3VPRyUyRml3bG5TYUNnJTNEJTNEOjRvWiUyQmYwRXhRaTFsUHdta1NXNk41QSUzRCUzRA`



##### 触发过程



- 流程



![SpringSecurity自动登录触发源码分析](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211271003798.png)





- 找到关键的过滤器



![image-20221126161049552](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261610625.png)



配置了新的类`RememberMeConfigurer`

```sh
Configures Remember Me authentication. This typically involves the user checking a box when they enter their username and password that states to "Remember Me".
```

这个类添加了一个`Filter`到 `spring security chain`

![image-20221126164157737](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261641816.png)

所以核心代码在这里`RememberMeAuthenticationFilter`



```java
RememberMeAuthenticationFilter rememberMeFilter = new RememberMeAuthenticationFilter(
      http.getSharedObject(AuthenticationManager.class), this.rememberMeServices);
```

![image-20221126164713009](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261647075.png)



这两个对象必须被指定, 否则会报错







## 持久化令牌

> 搞得好像很高级的样子，其实就是把我们前面的`PersistentRememberMeToken`对象存储到数据库中而已。

持久化令牌跟数据库相关, 与传统方式相比较, 多出了两个`key`: `series`和`token`.



**`series`仅在用户使用密码重新登录时更新，而 `token` 会在每一个新的`session`会话中都重新生成**



持久化令牌方案 **避免了散列加密方案中，一个令牌可以同时在多端登录的问题**，这是因为**每个`session`会话都会引发`token`的更新，即每个`token`仅支持单实例登录。**



**自动登录不会导致`series`变更，但每次自动登录都需要同时验证 `series`和 `token`两个值，所以这样的设计会更安全**



> 因为当该令牌还未使用过自动登录就被盗取时，系统会在非法用户验证通过后刷新 `token` 值，此时在合法用户的浏览器中，该`token`值已经失效。当合法用户使用自动登录时，由于该`series`对应的 `token` 不同，系统可以推断该令牌可能已被盗用，从而做一些处理。例如，清理该用户的所有自动登录令牌，并通知该用户可能已被盗号等。



下图是这两个值的由来:

![image-20221126200952464](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262009540.png)

![image-20221126200905354](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262009510.png)



#### 怎么做?



创建表结构`create table persistent_logins (username varchar(64) not null, series varchar(64) primary key, token varchar(64) not null, last_used timestamp not null)`



```java
@Resource
private DataSource dataSource;

@Bean
public JdbcTokenRepositoryImpl tokenRepository() {
    JdbcTokenRepositoryImpl tokenRepository = new JdbcTokenRepositoryImpl();
    tokenRepository.setCreateTableOnStartup(true);
    tokenRepository.setDataSource(dataSource);
    return tokenRepository;
}
```



```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
    return httpSecurity
        .authorizeRequests()
        .anyRequest()
        .authenticated()
        .and()
        .formLogin()
        .permitAll()
        .and()
        .rememberMe()
        .tokenRepository(tokenRepository())
        .and()
        .csrf()
        .disable()
        .build();
}
```



这样就会把 `rememberMe`的数据保存到数据库了



#### 底层都做了什么?



![image-20221126155756328](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261557418.png)

![image-20221126155811220](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261558302.png)



对`token`的 `curd`





创建了一张表, ![image-20221126160246340](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261602423.png)



只要在登录的时候, 点击了 rememberme 就会在数据库创建

![image-20221126160339474](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261603578.png)



![image-20221126160652681](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261606812.png)



## 二次校验功能的实现



先给出规则:

- `authenticated`方法: 不论是账号密码方式登录还是`rememberMe`方式登录都可以访问url
- `.antMatchers("remember").rememberMe()`方法: 只有`rememberMe`方式认证完毕后才能访问`url`, 其他方式都不可以
- `.antMatchers("again").fullyAuthenticated()`方法: 只能使用账户密码方式登录才能访问`url`, `rememberMe`方式访问不行



> 只要记住:
>
> **通用**
>
> **只能rememberMe**
>
> **只能账户密码**



现在我们以密码登录和记住我登录两种方式登录我们的网页



密码登录比记住我登录安全, 所以我们的 url 也分为两种类型, 敏感型和非敏感型



敏感型需要输入密码登录, 非敏感型 两种方式都能够登录



现在就能够有这种情况, 我们配置一个只能够通过`rememberMe`访问的`url`: `/remember`

另外再配置一个只能够使用账号密码方式访问的`url`: `/auth`

还有一个两种方式都能访问的`url`: `/both`



> 这里注意, 登录页面输入账号密码登录就是`fullyAuthenticated`模式登录, 即便你选择了`rememberMe`按钮记住我登录也算`fullyAuthenticated`方式登录

### 实战



```java
@RestController
@Slf4j
public class IndexController {
	
	@GetMapping("remember")
	public String remember() {
		return "remember";
	}
	
	@GetMapping("auth")
	public String auth() {
		return "auth";
	}
	
	@GetMapping("both")
	public String both() {
		return "both";
	}
	
}
```



```java
@Configuration
public class SecurityConfig {
	
	@Resource
	private DataSource dataSource;
	
	@Bean
	public JdbcTokenRepositoryImpl tokenRepository() {
		JdbcTokenRepositoryImpl tokenRepository = new JdbcTokenRepositoryImpl();
		// 是否让 JdbcTokenRepositoryImpl 类创建表结构
		tokenRepository.setCreateTableOnStartup(false);
		// 设置数据源
		tokenRepository.setDataSource(dataSource);
		return tokenRepository;
	}
	
	@Bean
	public PasswordEncoder passwordEncoder() {
		return PasswordEncoderFactories.createDelegatingPasswordEncoder();
	}
	
	@Bean
	public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
		return httpSecurity
				.authorizeRequests()
				.antMatchers("/remember").rememberMe() // 通过remember方式才能访问
				.antMatchers("/auth").fullyAuthenticated() // 账户密码方式认证但没有rememberme方式的用户, 则可以访问
				.anyRequest().authenticated() // 任何账户密码认证的用户都可以访问
				.and()
				.formLogin()
				.and()
				.rememberMe() // // 启动rememberMe功能
//				.key("zhazha")
				.tokenRepository(tokenRepository()) // 添加到 rememberMe 中
				.and().csrf().disable()
				.build();
	}
	
}
```



![image-20221128065932231](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211280659395.png)



![image-20221128070020497](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211280700588.png)



> 配置完成之后, 你会发现不管你在登录的时候是否点击了 `rememberMe` 按钮, `/remember` url 都无法访问, 都是没有权限, 因为他们都是账号密码方式登录, 而非`rememberMe` 方式登录, **直到你关闭浏览器, 再打开浏览器, 此时访问我们的`remember` url你会发现它可以直接登录, 而`auth` url 不能访问了**, 大意是**关闭浏览器再打开就创建了一个新的会话, 此时就会执行一次自动登录, 也就是`rememberMe`方式登录, 此时被配置为`fullyAuthenticated`的`/auth`就无法访问了**



根据上面的提示, 我们在**实战中应该保护的是`/auth` url, 所以`/remember` url 就不要配置 `rememberMe`了**, 直接删除掉

```java
    @Bean
   public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
      return httpSecurity
            .authorizeRequests()
//          .antMatchers("/remember").rememberMe() // 通过remember方式才能访问
            .antMatchers("/auth").fullyAuthenticated() // 账户密码方式认证但没有rememberme方式的用户, 则可以访问
            .anyRequest().authenticated() // 任何账户密码认证的用户都可以访问
            .and()
            .formLogin()
            .and()
            .rememberMe() // // 启动rememberMe功能
//          .key("zhazha")
            .tokenRepository(tokenRepository()) // 添加到 rememberMe 中
            .and().csrf().disable()
            .build();
   }
```



意思是说, 只要是需要保护的 `url` 全部挂上`fullyAuthenticated`, 只有使用密码登录才能访问



现在三个 url 都可以访问



![image-20221128070236558](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211280702636.png)

![image-20221128070257678](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211280702781.png)



**此时关闭浏览器, 再打开浏览器, 此时再访问`/auth` 将自动跳转到 登录页面**

![动画](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211280707201.gif)



## 踩坑





