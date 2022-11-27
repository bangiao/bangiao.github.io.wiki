---
title: "17SpringSecurity-记住我"
date: 2022-11-25 15:51:17
categories: "springcloud"
tags: 
    - SpringSecurity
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

1. rememberme服务创建和保存cookie的过程
2. 触发cookie rememberme机制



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

这个类添加了一个Filter到 spring security chain

![image-20221126164157737](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261641816.png)

所以核心代码在这里`RememberMeAuthenticationFilter`



```java
RememberMeAuthenticationFilter rememberMeFilter = new RememberMeAuthenticationFilter(
      http.getSharedObject(AuthenticationManager.class), this.rememberMeServices);
```

![image-20221126164713009](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211261647075.png)



这两个对象必须被指定, 否则会报错







## 持久化令牌



持久化令牌跟数据库相关, 与传统方式相比较, 多出了两个`key`: `series`和`token`.





`series`的作用有点像乐观锁的 `version`, 每次在用户使用密码登录时更新一个新的值

`token`的作用在每次更新`session`会话时重新发布一个新的值

下图是这两个值的由来:

![image-20221126200952464](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262009540.png)

![image-20221126200905354](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211262009510.png)



> 说白了, 一个在使用密码登录时, 一个在会话`session`更新时



#### 优点



1. 持久化令牌方案 避免了散列加密方案中，一个令牌可以同时在多端登录的问题，这是因为每个`session`会话都会引发`token`的更新，即每个`token`仅支持单实例登录
2. 服务可以更容易发现用户账号被盗. `series`和`token`在每次自动登录时都需要验证, 现在假设甲的`series = 1, token = 1`, 乙拿走了甲的这两个参数, 登录之后 `token` 将会被改变, 因为会话不同了, 此时甲再拿着 `token = 1` 去访问时, 服务器就会发现, 甲的 `token`不对, 直接提醒甲账号在别处登录



#### 怎么做?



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



## 踩坑





