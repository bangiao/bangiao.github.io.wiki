---
title: "18SpringSecurity-会话管理"
date: 2022-11-25 15:51:17
categories: "springcloud"
tags: 
    - SpringSecurity
    - 认证
    - 登录
    - 源码分析
    - 过滤器
    - 会话管理
---



# 会话并发管理

## 什么是会话?



当用户通过浏览器登录成功后, 用户和系统之间便会保持一个会话(用户端会存储一个叫`sessionId`的属性), 通过这个会话, 系统可以确定出访问用户的身份.

> 用户端借助`sessionId`去访问服务端, 根据服务端去查找相应的`session`会话相关信息, 以找到相应的用户身份

`SpringSecuity`和会话相关的功能由`SessionManagementFilter`和`SessionAuthenticationStrategy`接口的组合来处理, 过滤器委托该策略接口对会话进行处理, 比较典型的用法有防止会话固定攻击, 配置会话并发数等



## 会话并发管理



一个用户持有多个会话, 如果一台设备有一个会话的话, 那么一个用户就有在多台设备上登录



### quick start



#### 挤人下线方案



```java
@Configuration
public class SecurityConfig {
	
	@Bean
	public ObjectMapper objectMapper() {
	    return new ObjectMapper();
	}
	
	@Bean
	public UserDetailsService inMemoryUserDetailsManager() {
		InMemoryUserDetailsManager userDetailsManager = new InMemoryUserDetailsManager();
		userDetailsManager.createUser(User.withUsername("zhazha")
				.password("{noop}123456")
				.roles("admin")
				.build());
		userDetailsManager.createUser(User.withUsername("user")
				.password("{noop}123456")
				.roles("user")
				.build());
		return userDetailsManager;
	}
	
	@Bean
	public HttpSessionEventPublisher httpSessionEventPublisher() {
		return new HttpSessionEventPublisher();
	}
	
	@Bean
	public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
		return httpSecurity
				.csrf().disable()
				.sessionManagement() // 设置 session 配置管理
				.sessionCreationPolicy(SessionCreationPolicy.IF_REQUIRED) // 设置session创建策略
				.maximumSessions(1) // 设置最大会话数
//				.expiredUrl("/login") // session 被挤下线之后, 跳转的位置
				.expiredSessionStrategy(event -> { // 在前后端分离的情况下, 则不能使用上面的 expiredUrl, 但可以使用 expiredSessionStrategy
					HttpServletResponse response = event.getResponse();
					response.setContentType(MediaType.APPLICATION_JSON_VALUE);
					HashMap<String, Object> result = new HashMap<>();
					result.put("status", 500);
					result.put("msg", "当前会话失效, 请重新登录");
					String s = objectMapper().writeValueAsString(result);
					response.getWriter().write(s); // 写入响应缓存
					response.flushBuffer(); // 刷新缓存
				})
				.and().and()
				.authorizeRequests()
				.anyRequest()
				.authenticated()
				.and()
				.formLogin()
				.and().build();
	}
	
}
```



关键代码:

![image-20221127131833403](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211271318334.png)



#### 不让挤下线方案



关键代码`.maxSessionsPreventsLogin(true)`



如果设置为 `true`, 则在达到最大的`session`数量时, 阻止用户认证. 否则(设置为 false, 默认情况), 访问时允许重新认证用户并且前一次认证的`session`被置为过期状态. 前一个认证成功的用户在再次访问时由于`session`过期将被重定向到`expiredUrl(String)`配置的地址. 这种情况的好处在于管理员不再需要手动干预或者等待他们的`session`过期.



### 存在的问题



**从容量上来说，服务器内存有限**，除了系统正常运行的消耗，留给`session`的空间不多，当访问量增大时，内存就会捉襟见肘。

**从稳定性上来说，Session依赖于内存**，而内存并非持久性存储容器，就算服务器本身是可靠的，但当部署在上面的服务停止或重启时，也会导致所有会话状态丢失。



## 怎么做到的?



`SessionManagementConfigurer`中添加了核心过滤器`SessionManagementFilter`



> 待续





# 会话固定攻击和防御



