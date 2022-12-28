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
				.key("zhazha") // 这里有点像撒盐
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



> 小白: "直接暴露了我们的remember me的配置，也就是`series`和`token`。存在安全隐患吧?"
>
> 小黑: "是的, 这样黑客就可以根据他截获的`cookie`中`remember me`的值进行伪造访问，直接获取到我们数据库中个人信息。"
>
> 小黑: "如果我们仔细查看`TokenBasedRememberMeServices`的话，就会发现他每一次的`remember-me`的值都不会改变。这样更加不安全."

![image-20221228002846781](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212280117322.png)

> 小黑: "真的要买就4行核心代码。第1部分主要是拿到过期时间，第2部分拿到内存中的用户信息，第3部分就是创建出一个签名，最后对比一下完事。所以这样子的话，最后客户端`cookie`的值还是不会发生任何的改变。"

![image-20221228002312886](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212280117324.png)

> 但是spring security也提供了一些解决方案。我们只要进自定义的`TokenRepository`, 我们就会走`PersistentTokenBasedRememberMeServices`, 这里的`token`会不断发生变化, 这样虽然还是能够被窃取一次, 但总体安全, 我们还能够配合`_csrf`进行验证,基本上完美解决窃取问题

![image-20221228005251544](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212280117325.png)



## 持久化令牌



> 将令牌从内存转移到数据库



> 小黑: "这种方式是换了一种策略去实现`remember-me`功能。使用`TokenBasedRememberMeServices`变成使用`PersistentTokenBasedRememberMeServices`"
>
> 小白: "那我们要怎么去切换这种策略呢？"
>
> 小黑: "非常简单，存在两种方式。"

```java
httpSecurity.rememberMe()
      // .rememberMeServices(new PersistentTokenBasedRememberMeServices("1112", 
      //      userDetailsService(), tokenRepository())) // 第一种
      .tokenRepository(tokenRepository()) // 第二种
```

> 小白: "两相对比一下，我喜欢第二种方式"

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



##### 小白方案

> 小黑: "小白我考考你, 如果让你设计`rememberMe`功能，你要怎么设计？"
>
> 小白: "让我设计的话我会将 `session`中的内容读写出来存放到数据库中或者是第三方缓存中，这样即使微服务重启或者用户关闭浏览器等, 就会第一时间读取到这些数据。"
>
> 小白: "所以我需要在`session`中没有我们的用户信息时，先判断一下我们存储的数据库是否存在用户信息，然后再考虑是否实施用户登录行为。"
>
> 小黑: "这我就有话说了, 服务端的`session`过期了, 那你怎么查到我们数据库中的数据呢?"
>
> 小白: "我想想, 我觉得可以存储到 `cookie` 中, 但时候先解析`cookie`看看能不能拿到相关数据先"
>
> 小黑: 你说的流程大体都对，但实际上还是有一些问题的。
>
> - 第1点，你的session的内容太多了，其实只需要存储一些必须的东西，就是比如说用户名, 创建时间等。如果你session中的所有内容都拷贝并保存在数据库的话，会导致资源的浪费，毕竟用户很多。
>
> - 第2点, 我们对存储的数据也是有要求的，存储的数据必须保证它是唯一的。存储的数据还需要一些日期。因为可能会有同名用户多次登录的情况。而且是在不同的设备上。
> - 第3点，如果用户在跨设备上使用的话，那么那么你这台设备就必须要有一个唯一匹配的数据。比如你的账户小明在a电脑上登录了，现在你去网吧，电脑上也登录了小明这个用户，那你怎么判断是在电脑A上登录还是在网吧电脑上登录的呢？所以在电脑上还是需要存放一些唯一标识的，这就跟上面第2点对上了。





我分为两个部分:

1. `rememberme`服务创建和保存`cookie`的过程
2. 触发`cookie rememberme`机制



##### 创建和保存的过程



- 流程

> 所以下面这张图是有问题的，如果用默认的流程走的话，它不会走`PersistentTokenBasedRememberMeServices`类, 而是`TokenBasedRememberMeServices`

![记住我在自动登录时的源码分析](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211271130581.png)



如果你仔细研究过源码的话，你可以发现在认证成功的源码最后会有一个 `successfulAuthentication`函数. 这个函数最后保存了登录成功`remember-me`个人信息。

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



> 小白: "这样客户端就可以利用`cookie`拿到我们存储的个人信息了。"

##### 触发过程



- 流程



![SpringSecurity自动登录触发源码分析](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211271003798.png)



下面是`PersistentTokenRepository`接口



![image-20221126155756328](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261557418.png)

![image-20221126155811220](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261558302.png)



对`token`的 `curd`





创建了一张表, ![image-20221126160246340](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261602423.png)



只要在登录的时候, 点击了 rememberme 就会在数据库创建

![image-20221126160339474](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261603578.png)



![image-20221126160652681](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261606812.png)



## 二次校验功能的实现



> 很多敏感URL，需要二次输入密码认证。所以便拥有了本章的内容。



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



## 实战2: 前后端分离remember-me



前后端分离无非是`request`跟`response`的参数读写一般是通过JSON的方式。和传统方式的区别就在这里了。



所以我们只要关注在整个认证流程中读取和写入`request`和`response`的点, 只要发现从这里面读取出任何的参数或者写出任何参数，都全部改成`JSON`。



所以我们要重写`UsernamePasswordAuthenticationFilter`过滤器也是如此。

`remember-me`功能的对于`request`和`response`的读写只要关注`RememberMeServices`接口便可



从整个rememberme功能之中，只有这么一个函数需要特别注意。

![image-20221228183524442](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212281845164.png)

![image-20221228183601841](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212281845166.png)



所以我们重写这段代码：

这段是request读相关代码修改

```java
public class MyRememberMeService extends PersistentTokenBasedRememberMeServices {
   
   private static Field alwaysRememberF;
   
   static {
      try {
         Class<AbstractRememberMeServices> clazz = AbstractRememberMeServices.class;
         alwaysRememberF = clazz.getDeclaredField("alwaysRemember");
         alwaysRememberF.setAccessible(true);
      } catch (Exception e) {
         e.printStackTrace();
      }
   }
   
   public MyRememberMeService(String key, UserDetailsService userDetailsService, PersistentTokenRepository tokenRepository) {
      super(key, userDetailsService, tokenRepository);
   }
   
   @SneakyThrows
   @Override
   protected boolean rememberMeRequested(HttpServletRequest request, String parameter) {
      if (getAlwaysRemember()) {
         return true;
      }
      // 这里在认证器的时候, 需要读取出来保存到 request 的 attribute 中
      String paramValue = (String) request.getAttribute(parameter);
      if (paramValue != null) {
         return "true".equalsIgnoreCase(paramValue) || "on".equalsIgnoreCase(paramValue)
               || "yes".equalsIgnoreCase(paramValue) || "1".equals(paramValue);
      }
      return false;
   }
   
   public boolean getAlwaysRemember() throws IllegalAccessException {
      return (boolean) alwaysRememberF.get(this);
   }
   
}
```



还有这段也是request读相关修改

```java
public class LoginFilter extends UsernamePasswordAuthenticationFilter {
   
   @Resource
   private ObjectMapper objectMapper;
   
   @Resource
   private MyRememberMeService myRememberMeService;
   
   @SneakyThrows
   @Override
   public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response) throws AuthenticationException {
      if (!"POST".equals(request.getMethod())) {
         throw new AuthenticationServiceException("Authentication method not supported: " + request.getMethod());
      }
      String contentType = request.getContentType();
      if (MediaType.APPLICATION_JSON_VALUE.equals(contentType) || MediaType.APPLICATION_JSON_UTF8_VALUE.equals(contentType)) {
         Map map = objectMapper.readValue(request.getInputStream(), Map.class);
         String username = (String) map.get(this.getUsernameParameter());
         username = (username != null) ? username.trim() : "";
         String password = (String) map.get(this.getPasswordParameter());
         password = (password != null) ? password : "";
         UsernamePasswordAuthenticationToken authRequest = UsernamePasswordAuthenticationToken.unauthenticated(username,
               password);
         // Allow subclasses to set the "details" property
         setDetails(request, authRequest);
         // 记住我配置读取
//       String memberMeValue = (String) map.get(AbstractRememberMeServices.DEFAULT_PARAMETER);
//       request.setAttribute(AbstractRememberMeServices.DEFAULT_PARAMETER, memberMeValue);
         String memberMeValue = (String) map.get(myRememberMeService.getParameter());
         request.setAttribute(myRememberMeService.getParameter(), memberMeValue);
         return this.getAuthenticationManager().authenticate(authRequest);
      } else {
         return super.attemptAuthentication(request, response);
      }
   }
}
```



全部使用 json 方式单独重写就行



而在`response`写的整个过程全部放在 `SecurityConfig`类中:


```java
@Slf4j
@Configuration
public class SecurityConfig {
   
   @Resource
   private DataSource dataSource;
   @Resource
   private AuthenticationConfiguration authenticationConfiguration;
   
   @Bean
   public UserService userDetailsService() throws Exception {
      return new UserService();
   }
   
   @Bean
   public JdbcTokenRepositoryImpl tokenRepository() {
      JdbcTokenRepositoryImpl tokenRepository = new JdbcTokenRepositoryImpl();
      tokenRepository.setCreateTableOnStartup(false);
      tokenRepository.setDataSource(dataSource);
      return tokenRepository;
   }
   
   @Bean
   public PasswordEncoder passwordEncoder() {
      return PasswordEncoderFactories.createDelegatingPasswordEncoder();
   }
   
   @Bean
   public MyRememberMeService myRememberMeService() throws Exception {
       return new MyRememberMeService(UUID.randomUUID().toString(), userDetailsService(), tokenRepository());
   }
   
   @Bean
   public LoginFilter loginFilter() throws Exception {
      LoginFilter loginFilter = new LoginFilter();
      loginFilter.setUsernameParameter("username");
      loginFilter.setPasswordParameter("password");
      loginFilter.setRememberMeServices(myRememberMeService()); // 在登录成功时设置的 rememberMeService
      loginFilter.setAuthenticationManager(authenticationConfiguration.getAuthenticationManager());
      loginFilter.setAuthenticationSuccessHandler((request, response, authentication) -> {
         HashMap<String, Object> result = new HashMap<>();
         result.put("msg", "登录成功");
         result.put("status", 200);
         result.put("authentication", authentication);  // 返回用户权限信息
         response.setContentType("application/json;charset=UTF-8");
         response.setStatus(200);
         String string = JSONUtil.toJsonStr(result);
         response.getWriter().print(string);
      });
      loginFilter.setAuthenticationFailureHandler((request, response, exception) -> {
         log.info("登录失败", exception);
         HashMap<String, Object> result = new HashMap<>();
         result.put("msg", "登录失败");
         result.put("status", 401);
         response.setContentType("application/json;charset=UTF-8");
         response.setStatus(401);
         String string = JSONUtil.toJsonStr(result);
         response.getWriter().print(string);
      });
      return loginFilter;
   }
   
   @Bean
   public ObjectMapper objectMapper() throws Exception {
       return new ObjectMapper();
   }
   
   @Bean
   public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
      httpSecurity
            .authorizeRequests()
            .antMatchers("/auth").fullyAuthenticated()
            .anyRequest().authenticated()
      ;
      
      httpSecurity.formLogin()
            .permitAll();
      
      httpSecurity.logout(logoutConfigurer -> {
         logoutConfigurer.logoutUrl("/logout");
         logoutConfigurer.logoutSuccessHandler((request, response, authentication) -> {
            HashMap<String, Object> map = new HashMap<>();
            map.put("status", 200);
            map.put("msg", "注销成功");
            response.setContentType(MediaType.APPLICATION_JSON_UTF8_VALUE);
            PrintWriter writer = response.getWriter();
            writer.print(JSONUtil.toJsonStr(map));
         });
         logoutConfigurer.clearAuthentication(true);
         logoutConfigurer.invalidateHttpSession(true);
         logoutConfigurer.permitAll();
      });
      
      httpSecurity.rememberMe()
            .rememberMeServices(myRememberMeService()) // 在触发自动登录时设置的 rememberMeService
            .tokenValiditySeconds(60 * 60 * 24 * 7)
      ;
      
      httpSecurity.csrf().disable();
      
      httpSecurity.exceptionHandling()
            .authenticationEntryPoint((request, response, authException) -> {
               log.error("认证失效, 请重新认证", authException);
               Map<String, Object> map = new HashMap<>();
               // 保存数据
               map.put("status", 403);
               map.put("msg", "认证失败, 请重新认证!");
               // 设置返回消息类型
               response.setHeader("Content-type", "text/html;charset=UTF-8");
               response.setCharacterEncoding("utf-8");
               response.setContentType("application/json;charset=UTF-8");
               // 返回给请求端
               response.getWriter().write(JSONUtil.toJsonStr(map));
            })
            .accessDeniedHandler((request, response, accessDeniedException) -> {
               log.error("你没有权限, 请切换角色", accessDeniedException);
               Map<String, Object> map = new HashMap<>();
               // 保存数据
               map.put("status", 403);
               map.put("msg", "抱歉, 您没有权限访问, 请切换角色!");
               // 设置返回消息类型
               response.setHeader("Content-type", "text/html;charset=UTF-8");
               response.setCharacterEncoding("utf-8");
               response.setContentType("application/json;charset=UTF-8");
               // 返回给请求端
               response.getWriter().write(JSONUtil.toJsonStr(map));
            })
      ;
      
      httpSecurity.userDetailsService(userDetailsService());
      
      httpSecurity.addFilterBefore(loginFilter(), UsernamePasswordAuthenticationFilter.class);
      
      return httpSecurity.build();
   }
   
}
```



其中这几个地方要特别关注。



![image-20221228184245062](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212281845167.png)



![image-20221228184312031](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212281845168.png)



剩下的都是一些常规操作。

```java
@Slf4j
@Getter
@Setter
public class UserService implements UserDetailsService {
   
   @Resource
   private UsersMapper usersMapper;
   
   private boolean isRealDelete = false;
   
   @Override
   public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
      // TODO zhazha 权限还没搞
      return (UserDetails) Optional.ofNullable(usersMapper.selectOneByUsernameAndEnabledTrue(username))
            .orElseThrow(() -> new UsernameNotFoundException("找不到用户"));
   }
}
```



> 可以去我的仓库查看相关源码: `remember_me2-spring-security`
>
> ![image-20221228184438307](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212281845169.png)
>
> [springcloud_study_parent: 微服务学习 - Gitee.com](https://gitee.com/bangiao_admin/springcloud_study_parent/tree/spring_security/remember_me2-spring-security)