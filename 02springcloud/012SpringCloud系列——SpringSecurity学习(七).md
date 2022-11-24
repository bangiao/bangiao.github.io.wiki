---
title: "012SpringCloud系列——SpringSecurity学习(七)"
date: 2022-11-15 09:44:46
categories: "springcloud"
tags: 
    - SpringSecurity
    - 认证
    - 登录
    - 角色
    - 源码分析
    - 过滤器
theme: nico
---

# Spring Security简介



## 是什么?



是一个安全管理框架



### 核心功能是什么?



- 认证

- 授权



![image-20221113034753386](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130347536.png)



### 认证



spring security提供了: 

![image-20221113034919624](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130349711.png)

还可以依靠第三方依赖来自定义

### 授权



无论采用了上面哪种认证方式，都不影响在Spring Security中使用授权功能。`SpringSecurity`支持**基于URL的请求授权、支持方法访问授权、支持SpEL访问控制、支持域对象安全(ACL)，同时也支持动态权限配置、支持RBAC权限模型等**，总之，我们常见的权限管理需求，Spring Security基本上都是支持的。





### 其他



`SpringSecurity`还提供了HTTP防火墙功能, 拦截大量非法请求, 防止网络攻击.





## 整体架构



### 认证和授权



#### 认证



```java
public interface Authentication extends Principal, Serializable {

   Collection<? extends GrantedAuthority> getAuthorities();
   // 获取用户密码
   Object getCredentials();
   // 获取用户携带的详细信息, 可能是当前请求之类等
   Object getDetails();
   // 用来获取当前用户，例如是一个用户名或者一个用户对象。
   Object getPrincipal();
   // 当前用户是否认证成功。
   boolean isAuthenticated();

   void setAuthenticated(boolean isAuthenticated) throws IllegalArgumentException;

}
```



当用户使用用户名/密码登录或使用 `Remember-me`登录时，都会对应一个不同的`Authentication`实例。



Spring Security中的认证工作主要由`AuthenticationManager`接口来负责，下面来看一下该接口的定义:



```java
public interface AuthenticationManager {
	Authentication authenticate(Authentication authentication) throws AuthenticationException;
}
```



`AuthenticationManager` 只有一个`authenticate`方法可以用来做认证，该方法有三个不同的返回值:

- 返回`Authentication`，表示认证成功。
- 抛出`AuthenticationException`异常，表示用户输入了无效的凭证。
- 返回null，表示不能断定。



`AuthenticationManager`最主要的实现类是`ProviderManager`，`ProviderManager`管理了众多的`AuthenticationProvider`实例，`AuthenticationProvider`有点类似于`AuthenticationManager`，但是`AuthenticationProvider`多了一个 `supports`方法用来判断是否支持给定的`Authentication`类型。



![image-20221113041314895](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130413003.png)



由于`Authentication`拥有众多不同的实现类，这些不同的实现类又由不同的`AuthenticationProvider` 来处理，所以`AuthenticationProvider` 会有一个`supports`方法，用来判断当前的`Authentication Provider`是否支持对应的`Authentication`。

![image-20221113042305473](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130423552.png)

在一次完整的认证流程中，可能会同时存在多个`AuthenticationProvider`（例如，项目同时支持`form`表单登录和短信验证码登录)，多个`AuthenticationProvider`统一由`ProviderManager`来管理。同时，`ProviderManager`具有一个可选的`parent`，如果所有的 `AuthenticationProvider`都认证失败，那么就会调用`parent`进行认证。`parent`相当于一个备用认证方式，即各个`AuthenticationProvider`都无法处理认证问题的时候，就由`parent`出场收拾残局。

![spring-security认证流程图](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130440410.png)

#### 授权



当完成认证后，接下来就是授权了。在Spring Security的授权体系中，有两个关键接口:

- `AccessDecisionManager`
- `AccessDecisionVoter`



`AccessDecisionVoter`是一个投票器，投票器会检查用户是否具备应有的角色，进而投出赞成、反对或者弃权票: `AccessDecisionManager`则是一个决策器，来决定此次访问是否被允许。`AccessDecisionVoter`和 `AccessDecisionManager`都有众多的实现类，在.`AccessDecisionManager`中会挨个遍历`AccessDecisionVoter`，进而决定是否允许用户访问，因而`AccessDecisionVoter`和`AccessDecisionManager` 两者的关系类似于`AuthenticationProvider` 和`ProvidenManager`的关系。



在Spring Security 中，用户请求一个资源（通常是一个网络接口或者一个Java方法）所需要的角色会被封装成一个`ConfigAttribute`对象，在`ConfigAttribute`中只有一个`getAttribute`方法,该方法返回一个String字符串,就是角色的名称。一般来说,角色名称都带有一个`ROLE_`前缀，投票器`AccessDecisionVoter` 所做的事情，其实就是比较用户所具备的角色和请求某个资源所需的 `ConfigAttribute`之间的关系。



![授权过程](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130447408.png)



#### web



`SpringSecurity`的过滤器列表:

![image-20221113045141957](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130451077.png)

![image-20221113045206974](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130452065.png)



开发者所见到的Spring Security提供的功能，都是通过这些过滤器来实现的，这些过滤器按照既定的优先级排列，最终形成一个过滤器链。开发者也可以自定义过滤器，并通过`@Order`注解去调整自定义过滤器在过滤器链中的位置。



需要注意的是，默认过滤器并不是直接放在 Web 项目的原生过滤器链中，而是通过一个`FilterChainProxy`来统一管理。Spring Security 中的过滤器链通过`FilterChainProxy`嵌入到Web项目的原生过滤器链中，如下图所示。



![image-20221113045512172](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130455255.png)



在Spring Security 中，这样的过滤器链不仅仅只有一个，可能会有多个，如下图所示。

![image-20221113045607173](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130456252.png)

当存在多个过滤器链时，多个过滤器链之间要指定优先级，当请求到达后，会从`FilterChainProxy`进行分发，先和哪个过滤器链匹配上，就用哪个过滤器链进行处理。当系统中存在多个不同的认证体系时，那么使用多个过滤器链就非常有效。



`FilterChainProxy`作为一个顶层管理者，将统一管理Security Filter。`FilterChainProxy`本身将通过Spring框架提供的`DelegatingFilterProxy`整合到原生过滤器链中，所以上图所示的框架还可以做进一步的优化，如下图所示。

![image-20221113045944165](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130459245.png)



#### 登录数据保存



如果不使用 `Spring Security`这一类的安全管理框架，大部分的开发者可能会将登录用户数据保存在`Session`中, 

事实上,Spring Security也是这么做的.

但是,为了使用方便, Spring Security在此基础上还做了一些改进，其中最主要的一个变化就是**线程绑定**。

当用户登录成功后,Spring Security会**将登录成功的用户信息保存到`SecurityContextHolder`中**。`SecurityContextHolder` 中的**数据保存默认是通过`ThreadLocal`**来实现的，使用`ThreadLocal`创建的变量只能被当前线程访问，不能被其他线程访问和修改，**也就是用户数据和请求线程绑定在一起**。



当登录请求处理完毕后，Spring Security 会将`SecurityContextHolder`中的数据拿出来保存到`Session`中，同时将`SecurityContextHolder` 中的数据清空。

以后每当有请求到来时，Spring Security就会先从`Session`中取出用户登录数据，保存到`SecurityContextHolder`中，方便在该请求的后续处理过程中使用

同时在请求结束时将`SecurityContextHolder` 中的数据拿出来保存到`Session`中，然后将`SecurityContextHolder`中的数据清空。



这一策略非常方便用户在 `Controller` 或者`Service`层获取当前登录用户数据

但是带来的另外一个问题就是，在子线程中想要获取用户登录数据就比较麻烦。

Spring Security对此也提供了相应的解决方案，如果开发者使用`@Async`注解来开启异步任务的话，那么只需要添加如下配置，使用Spring Security提供的异步任务代理，就可以在异步任务中从 `SecurityContextHolder`里边获取当前登录用户的信息:

![image-20221113050955659](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211130509741.png)



# 认证



## 快速入门



1. 添加依赖

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

2. 创建controller

```java
@RestController
@Slf4j
public class HelloController {
	
    @GetMapping("hello")
    public String hello() {
    	return "hello spring security";
    }
    
}
```



接下来访问 /hello 等 任意 url 都会跳转到 /login , 对包括 /login, 他会重定向一次, 可以考虑将 login 也给加入到白名单



而由于密码没有配置, 默认 是 user 密码默认为 UUID , 输出在启动控制台中, 需要你去查找



### 源码流程简要分析

![image-20221113085111296](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113085111296.png)



客户端向服务端发送了两次请求, 第一次访问 /hello , 被 spring security 的过滤器 FilterSecurityIntercepotor 拦截, 抛出异常给 ExceptionTranslationFilter 重定向客户端url为 /login(get请求)



客户端写入账号和密码之后, 发出 /login(post请求) 进行账号密码认证



> 这里不要搞乱了:
>
> - get形式的 /login 地址是登录页面
>
> - post形式的 /login 地址为登陆页面的form表单请求地址, 是真正的认证账户密码地址



### 背后做了什么?



虽然上面做了最简单的配置, 但是 SpringSecurity 在背后做了很多的事情



- 开启 SpringSecurity 自动配置, 然后创建一个 `springSecurityFilterChain` 的过滤器, 并注入Spring容器中, 这个过滤器负责几乎所有的安全管理, 包括 认证, 授权等(`springSecurityFilterChain`代理了SpringSecurity的过滤器链)
- 创建一个UserDetailsService实例，UserDetailsService负责提供用户数据，默认的用户数据是基于内存的用户，用户名为user，密码则是随机生成的UUID字符串。
- 给用户生成一个默认的登录页面。
- 开启CSRF攻击防御。
- 开启会话固定攻击防御。集成X-XSS-Protection。
- 集成X-Frame-Options 以防止单击劫持。



#### 默认用户账号密码的生成





Spring Security中定义了`UserDetails` 接口来**规范开发者自定义的用户对象**，**这样方便一些旧系统、用户表已经固定的系统集成到Spring Security 认证体系中。**
UserDetails接口定义如下:

![image-20221113093539557](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113093539557.png)



![image-20221113093558047](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113093558047.png)

这是用户对象的定义，而负责提供用户数据源的接口是`UserDetailsService` ,`UserDetailsService`中只有一个查询用户的方法，代码如下:



```java
public interface UserDetailsService {
	UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```



`loadUserByUsername`有一个参数是`username`，这是用户在认证时传入的用户名，最常见的就是用户在登录表单中输入的用户名（实际开发时还可能存在其他情况，例如使用`CAS单点登录`时, `username`并非表单输入的用户名,而是`CAS Server`认证成功后回调的用户名参数)，开发者在这里拿到用户名之后，再去数据库中查询用户，最终返回一个`UserDetails`实例。
在实际项目中，一般需要开发者自定义`UserDetailsService` 的实现。如果开发者没有自定义`UserDetailsService` 的实现，`Spring Security`也为 `UserDetailsService` 提供了很多默认实现

![image-20221113094645604](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113094645604.png)

- `UserDetailsManager` 在 `UserDetailsService` 的基础上，继续定义了添加用户、更新用户、删除用户、修改密码以及判断用户是否存在共5种方法。
- `JdbcDaolmpl`在 `UserDetailsService` 的基础上，通过`spring-jdbc`实现了从数据库中查询用户的方法。
- `InMemoryUserDetailsManager`实现了`UserDetailsManager`中关于用户的增删改查方法,不过都是基于内存的操作，数据并没有持久化。
- `JdbcUserDetailsManager`继承自`JdbcDaolmpl`同时又实现了`UserDetailsManager`接口，因此可以通过`JdbcUserDetailsManager`实现对用户的增删改查操作，这些操作都会持久化到数据库中。不过`JdbcUserDetailsManager`有一个局限性,就是操作数据库中用户的SQL都是提前写好的，不够灵活，因此在实际开发中`JdbcUserDetailsManager`使用并不多。
- `CachingUserDetailsService` 的特点是会将`UserDetailsService`缓存起来。
- `UserDetailsServiceDelegator` 则是提供了`UserDetailsService` 的懒加载功能。
- `ReactiveUserDetailsServiceAdapter`是`webflux-web-security`模块定义的`UserDetailsService`实现。



在上面快速入门的情况下, SpringSecurity 默认使用的是 `InMemoryUserDetailsManager`, 将账号密码保存在内存中, 在这里可以看到



```java
@AutoConfiguration
@ConditionalOnClass(AuthenticationManager.class)
@ConditionalOnBean(ObjectPostProcessor.class)
@ConditionalOnMissingBean(
		value = { AuthenticationManager.class, AuthenticationProvider.class, UserDetailsService.class,
				AuthenticationManagerResolver.class },
		type = { "org.springframework.security.oauth2.jwt.JwtDecoder",
				"org.springframework.security.oauth2.server.resource.introspection.OpaqueTokenIntrospector",
				"org.springframework.security.oauth2.client.registration.ClientRegistrationRepository",
				"org.springframework.security.saml2.provider.service.registration.RelyingPartyRegistrationRepository" })
public class UserDetailsServiceAutoConfiguration {

	private static final String NOOP_PASSWORD_PREFIX = "{noop}";

	private static final Pattern PASSWORD_ALGORITHM_PATTERN = Pattern.compile("^\\{.+}.*$");

	private static final Log logger = LogFactory.getLog(UserDetailsServiceAutoConfiguration.class);

	@Bean
	@Lazy
	public InMemoryUserDetailsManager inMemoryUserDetailsManager(SecurityProperties properties,
			ObjectProvider<PasswordEncoder> passwordEncoder) {
        // private String name = "user";
        // private String password = UUID.randomUUID().toString();
		SecurityProperties.User user = properties.getUser();
        // 获得角色列表
		List<String> roles = user.getRoles();
        // 创建内存中保存的 用户名和密码
		return new InMemoryUserDetailsManager(
				User.withUsername(user.getName()).password(getOrDeducePassword(user, passwordEncoder.getIfAvailable()))
						.roles(StringUtils.toStringArray(roles)).build());
	}

    // 在密码前面加上 {noop}
	private String getOrDeducePassword(SecurityProperties.User user, PasswordEncoder encoder) {
		String password = user.getPassword();
        // 看看有没有在密码前面添加了密码类型字符串前缀 {xxxx}
		if (encoder != null || PASSWORD_ALGORITHM_PATTERN.matcher(password).matches()) {
			return password;
		}
        // 为密码添加 {noop} 密文前缀
		return NOOP_PASSWORD_PREFIX + password;
	}

}
```



![image-20221113095506501](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113095506501.png)



可以看出这些条件下才会启动该自动配置类, 配置用户名和密码

- 需要在`classpath`中有`AuthenticationManager.class`, 还需要`org.springframework.security.config.annotation.ObjectPostProcessor`在SpringBean容器中

- 在Spring容器中没有配置

  ```java
  AuthenticationManager.class, AuthenticationProvider.class, UserDetailsService.class, AuthenticationManagerResolver.class
  ```

  和一些其他类的情况下, 则加载`UserDetailsServiceAutoConfiguration`



看上面的源码可以发现

![image-20221113102414123](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113102414123.png)

password就是UUID, 用户名为 user



在这里可以发现

![image-20221113102532200](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113102532200.png)



![image-20221113102617171](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113102617171.png)



在 `application.yml` 中可以配置 用户名和密码



![image-20221113102909110](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113102909110.png)



#### 默认页面生成



##### 登录



在上面的案例中，一共存在两个默认页面，一个就是`/login`的登录页面，另外一个则是注销登录页面。当用户登录成功之后，在浏览器中输入`http://localhost:8080/logout`就可以看到注销登录页面，如图所示。

![image-20221113103209198](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113103209198.png)



现在的目的就是找找, 这两个网页在哪生成的



在前面的过滤器链可以发现这两个过滤器

![image-20221113103500301](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113103500301.png)



通过过滤器的名字就可以分辨出`DefaultLoginPageGeneratingFilter`过滤器用来生成默认的登录页面，`DefaultLogoutPageGeneratingFilter`过滤器则用来生成默认的注销页面。



先来看`DefaultLoginPageGeneratingFilter`。作为`Spring Security`过滤器链中的一员，在第一次请求`hello`接口的时候，就会经过`DefaultLoginPageGeneratingFilter`过滤器，但是由于`/hello`接口和登录无关，因此 `DefaultLoginPageGeneratingFilter`过滤器并未干涉`hello`接口。等到第二次重定向到`/login`页面的时候，这个时候就和 `DefaultLoginPageGeneratingFilter`有关系了，此时请求就会在`DefaultLoginPageGeneratingFilter` 中进行处理，生成登录页面返回给客户端。



我们来看一下`DefaultLoginPageGeneratingFilter` 的源码，源码比较长，这里仅列出核心部分:

```java
@Override
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
    throws IOException, ServletException {
    // 过滤器将会被 chain 自动调用
    doFilter((HttpServletRequest) request, (HttpServletResponse) response, chain);
}

private void doFilter(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
    throws IOException, ServletException {
    boolean loginError = isErrorPage(request);
    boolean logoutSuccess = isLogoutSuccess(request);
    if (isLoginUrlRequest(request) || loginError || logoutSuccess) {
        // 核心代码, 这里生成了SpringSecurity的默认 /login 网页
        String loginPageHtml = generateLoginPageHtml(request, loginError, logoutSuccess);
        response.setContentType("text/html;charset=UTF-8");
        response.setContentLength(loginPageHtml.getBytes(StandardCharsets.UTF_8).length);
        // 将网页源码写入
        response.getWriter().write(loginPageHtml);
        return;
    }
    // 下一个 Filter
    chain.doFilter(request, response);
}
```



![image-20221113110544532](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113110544532.png)



>  对了 _csrf 在这里被设置了

![image-20221113111029887](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113111029887.png)

```java
private String renderHiddenInputs(HttpServletRequest request) {
    StringBuilder sb = new StringBuilder();
    for (Map.Entry<String, String> input : this.resolveHiddenInputs.apply(request).entrySet()) {
        sb.append("<input name=\"");
        sb.append(input.getKey());
        sb.append("\" type=\"hidden\" value=\"");
        sb.append(input.getValue());
        sb.append("\" />\n");
    }
    return sb.toString();
}
```



这里需要分析这段代码, 才能发现 csrf 被设置了

```java
public final class DefaultLoginPageConfigurer<H extends HttpSecurityBuilder<H>>
		extends AbstractHttpConfigurer<DefaultLoginPageConfigurer<H>, H> {

    // 这里将 csrf 的值设置, 或者说提供了一个Function接口, 提供了 csrf
	private DefaultLoginPageGeneratingFilter loginPageGeneratingFilter = new DefaultLoginPageGeneratingFilter();

	@Override
	public void init(H http) {
		this.loginPageGeneratingFilter.setResolveHiddenInputs(DefaultLoginPageConfigurer.this::hiddenInputs);
	}

	private Map<String, String> hiddenInputs(HttpServletRequest request) {
        // 这里就是获取 csrf 的 value
		CsrfToken token = (CsrfToken) request.getAttribute(CsrfToken.class.getName());
		return (token != null) ? Collections.singletonMap(token.getParameterName(), token.getToken())
				: Collections.emptyMap();
	}

	@Override
	@SuppressWarnings("unchecked")
	public void configure(H http) {
		AuthenticationEntryPoint authenticationEntryPoint = null;
		ExceptionHandlingConfigurer<?> exceptionConf = http.getConfigurer(ExceptionHandlingConfigurer.class);
		if (exceptionConf != null) {
			authenticationEntryPoint = exceptionConf.getAuthenticationEntryPoint();
		}
		if (this.loginPageGeneratingFilter.isEnabled() && authenticationEntryPoint == null) {
			this.loginPageGeneratingFilter = postProcess(this.loginPageGeneratingFilter);
			http.addFilter(this.loginPageGeneratingFilter);
		}
	}

}
```

> 这个类省略了很多代码

在上面设置好的 Function 函数之后, 然后在

`DefaultLoginPageGeneratingFilter#renderHiddenInputs`这个函数中使用

```java
private String renderHiddenInputs(HttpServletRequest request) {
   StringBuilder sb = new StringBuilder();
   for (Map.Entry<String, String> input : this.resolveHiddenInputs.apply(request).entrySet()) {
      sb.append("<input name=\"");
      sb.append(input.getKey());
      sb.append("\" type=\"hidden\" value=\"");
      sb.append(input.getValue());
      sb.append("\" />\n");
   }
   return sb.toString();
}
```



最后促成了前端页面的

![image-20221113111827392](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113111827392.png)



另外这里配置了登录地址和登出地址

![image-20221113110822317](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/image-20221113110822317.png)

```java
private void init(UsernamePasswordAuthenticationFilter authFilter,
      AbstractAuthenticationProcessingFilter openIDFilter) {
   // 这里初始化了 /login 地址
   this.loginPageUrl = DEFAULT_LOGIN_PAGE_URL;
    // 这里设置了 登出 的地址
   this.logoutSuccessUrl = DEFAULT_LOGIN_PAGE_URL + "?logout";
   // 这里设置了登录错误的地址
   this.failureUrl = DEFAULT_LOGIN_PAGE_URL + "?" + ERROR_PARAMETER_NAME;
   if (authFilter != null) {
      initAuthFilter(authFilter);
   }
   if (openIDFilter != null) {
      initOpenIdFilter(openIDFilter);
   }
}
```



##### 登出



如果你仔细看`DefaultLoginPageConfigurer`类的代码

```java
public final class DefaultLoginPageConfigurer<H extends HttpSecurityBuilder<H>>
		extends AbstractHttpConfigurer<DefaultLoginPageConfigurer<H>, H> {

	private DefaultLoginPageGeneratingFilter loginPageGeneratingFilter = new DefaultLoginPageGeneratingFilter();

	private DefaultLogoutPageGeneratingFilter logoutPageGeneratingFilter = new DefaultLogoutPageGeneratingFilter();

	@Override
	public void init(H http) {
		this.loginPageGeneratingFilter.setResolveHiddenInputs(DefaultLoginPageConfigurer.this::hiddenInputs);
		this.logoutPageGeneratingFilter.setResolveHiddenInputs(DefaultLoginPageConfigurer.this::hiddenInputs);
		http.setSharedObject(DefaultLoginPageGeneratingFilter.class, this.loginPageGeneratingFilter);
	}

	private Map<String, String> hiddenInputs(HttpServletRequest request) {
		CsrfToken token = (CsrfToken) request.getAttribute(CsrfToken.class.getName());
		return (token != null) ? Collections.singletonMap(token.getParameterName(), token.getToken())
				: Collections.emptyMap();
	}

	@Override
	@SuppressWarnings("unchecked")
	public void configure(H http) {
		AuthenticationEntryPoint authenticationEntryPoint = null;
		ExceptionHandlingConfigurer<?> exceptionConf = http.getConfigurer(ExceptionHandlingConfigurer.class);
		if (exceptionConf != null) {
			authenticationEntryPoint = exceptionConf.getAuthenticationEntryPoint();
		}
		if (this.loginPageGeneratingFilter.isEnabled() && authenticationEntryPoint == null) {
			this.loginPageGeneratingFilter = postProcess(this.loginPageGeneratingFilter);
			http.addFilter(this.loginPageGeneratingFilter);
			LogoutConfigurer<H> logoutConfigurer = http.getConfigurer(LogoutConfigurer.class);
			if (logoutConfigurer != null) {
				http.addFilter(this.logoutPageGeneratingFilter);
			}
		}
	}

}
```



将会看到 登出 过滤器源码

```java
public class DefaultLogoutPageGeneratingFilter extends OncePerRequestFilter {

	private RequestMatcher matcher = new AntPathRequestMatcher("/logout", "GET");

	private Function<HttpServletRequest, Map<String, String>> resolveHiddenInputs = (request) -> Collections.emptyMap();

	@Override
	protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
			throws ServletException, IOException {
		if (this.matcher.matches(request)) {
			renderLogout(request, response);
		}
		else {
			filterChain.doFilter(request, response);
		}
	}

	private void renderLogout(HttpServletRequest request, HttpServletResponse response) throws IOException {
		StringBuilder sb = new StringBuilder();
		sb.append("<!DOCTYPE html>\n");
		sb.append("<html lang=\"en\">\n");
		sb.append("  <head>\n");
		sb.append("    <meta charset=\"utf-8\">\n");
		sb.append("    <meta name=\"viewport\" content=\"width=device-width, initial-scale=1, shrink-to-fit=no\">\n");
		sb.append("    <meta name=\"description\" content=\"\">\n");
		sb.append("    <meta name=\"author\" content=\"\">\n");
		sb.append("    <title>Confirm Log Out?</title>\n");
		sb.append("    <link href=\"https://maxcdn.bootstrapcdn.com/bootstrap/4.0.0-beta/css/bootstrap.min.css\" "
				+ "rel=\"stylesheet\" integrity=\"sha384-/Y6pD6FV/Vv2HJnA6t+vslU6fwYXjCFtcEpHbNJ0lyAFsXTsjBbfaDjzALeQsN6M\" "
				+ "crossorigin=\"anonymous\">\n");
		sb.append("    <link href=\"https://getbootstrap.com/docs/4.0/examples/signin/signin.css\" "
				+ "rel=\"stylesheet\" crossorigin=\"anonymous\"/>\n");
		sb.append("  </head>\n");
		sb.append("  <body>\n");
		sb.append("     <div class=\"container\">\n");
		sb.append("      <form class=\"form-signin\" method=\"post\" action=\"" + request.getContextPath()
				+ "/logout\">\n");
		sb.append("        <h2 class=\"form-signin-heading\">Are you sure you want to log out?</h2>\n");
		sb.append(renderHiddenInputs(request)
				+ "        <button class=\"btn btn-lg btn-primary btn-block\" type=\"submit\">Log Out</button>\n");
		sb.append("      </form>\n");
		sb.append("    </div>\n");
		sb.append("  </body>\n");
		sb.append("</html>");
		response.setContentType("text/html;charset=UTF-8");
		response.getWriter().write(sb.toString());
	}

	public void setResolveHiddenInputs(Function<HttpServletRequest, Map<String, String>> resolveHiddenInputs) {
		Assert.notNull(resolveHiddenInputs, "resolveHiddenInputs cannot be null");
		this.resolveHiddenInputs = resolveHiddenInputs;
	}

	private String renderHiddenInputs(HttpServletRequest request) {
		StringBuilder sb = new StringBuilder();
		for (Map.Entry<String, String> input : this.resolveHiddenInputs.apply(request).entrySet()) {
			sb.append("<input name=\"");
			sb.append(input.getKey());
			sb.append("\" type=\"hidden\" value=\"");
			sb.append(input.getValue());
			sb.append("\" />\n");
		}
		return sb.toString();
	}

}

```



从上述源码中可以看出，请求到来之后，会先判断是否是注销请求`/logout`，如果是`/logout`请求，则渲染一个注销请求的页面返回给客户端，渲染过程和前面登录页面的渲染过程类似,也是字符串拼接（这里省略了字符串拼接，读者可以参考`DefaultLogoutPageGeneratingFilter`的源码)﹔否则请求继续往下走，执行下一个过滤器。



## 自定义登录表单



### 快速入门



在`resources/templates`创建`login.html`页面, 自定义我们自己的网页

> 由于我们在 `templates` 创建`html`, 所以需要在`controller`下创建 `mapping`
>
> ```java
> @Controller
> @Slf4j
> public class LoginController {
> 	@GetMapping("/login")
> 	public String login() {
> 		return "login";
> 	}
> }
> ```

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>form-login</title>

    <link rel="stylesheet" href="css/font-awesome-4.7.0/css/font-awesome.min.css">
    <link rel="stylesheet" href="css/style.css">

</head>
<body>


<div class="materialContainer">
    <div class="box">
        <div class="title">form-登录</div>
        <form th:action="@{/doLogin}" method="post">
            <div class="input">
                <label for="name">用户名</label>
<!--	            <input type="text" name="username" id="name">-->
	            <input type="text" name="name" id="name">
                <span class="spin"></span>
            </div>
            <div class="input">
                <label for="pass">密码</label>
<!--	            <input type="password" name="password" id="pass">-->
	            <input type="password" name="pwd" id="pass">
                <span class="spin"></span>
            </div>
            <div class="button login">
                <button type="submit">
                    <span>登录</span>
                    <i class="fa fa-check"></i>
                </button>
            </div>
	        <div th:text="${session.SPRING_SECURITY_LAST_EXCEPTION}"></div>
        </form>
        <a href="javascript:" class="pass-forgot">忘记密码？</a>
    </div>

    <div class="overbox">
        <div class="material-button alt-2">
            <span class="shape"></span>
        </div>
        <div class="title">form-注册</div>
        <div class="input">
            <label for="regname">用户名</label>
            <input type="text" name="regname" id="regname">
            <span class="spin"></span>
        </div>
        <div class="input">
            <label for="regpass">密码</label>
            <input type="password" name="regpass" id="regpass">
            <span class="spin"></span>
        </div>
        <div class="input">
            <label for="reregpass">确认密码</label>
            <input type="password" name="reregpass" id="reregpass">
            <span class="spin"></span>
        </div>
        <div class="button">
            <button>
                <span>注册</span>
            </button>
        </div>
    </div>

</div>

<script src="js/jquery.min.js"></script>
<script src="js/index.js"></script>

</body>
</html>
```



> 值得注意的是, 我们将表单登录的`action`地址修改为 `doLogin`, 将原先的 `username`和`password`修改为`name`和`pwd`



我们对 `login.html` 的修改, 需要告知 spring security 



配置SpringSecurity配置类

```java
@Bean
public SecurityFilterChain securityWebFilterChain(HttpSecurity httpSecurity) throws Exception {
    return httpSecurity.authorizeHttpRequests()
        .anyRequest()
        .authenticated()
        .and()
        .formLogin()
        .loginPage("/login")
        .loginProcessingUrl("/doLogin")
        .defaultSuccessUrl("/index")
        .failureUrl("/login")
        .usernameParameter("name")
        .passwordParameter("pwd")
        .permitAll()
        .and()
        .csrf()
        .disable()
        .build();
}
```

- `authorizeRequests()`方法表示开启权限配置（该方法的含义其实比较复杂，我们在后面还会再次介绍该方法)，`.anyRequest().authenticated()`表示所有的请求都要认证之后才能访问。
- 有的读者会对`and()`方法表示疑惑，`and()`方法会返回`HttpSecurityBuilder`对象的一个子类(实际上就是`HttpSecurity`)，所以 `and()`方法相当于又回到`HttpSecurity`实例，重新开启新一轮的配置。如果觉得`and`(方法很难理解，也可以不用`and()`方法，在`.anyRequest().authenticated()`配置完成后直接用分号(;）结束，然后通过 `http.formLogin()`继续配置表单登录。
- `formLogin()`表示开启表单登录配置，`loginPage`用来配置登录页面地址`loginProcessingUrl`用来配置登录接口地址; `defaultSuccessUrl`表示登录成功后的跳转地址; `failureUrl`表示登录失败后的跳转地址; `usernameParameter`表示登录用户名的参数名称; `passwordParameter`表示登录密码的参数名称;  `permitAll` 表示跟登录相关的页面和接口不做拦截，直接通过。需要注意的是，`loginProcessingUrl`、`usernameParameter`、`passwordParameter`需要和`login.html`中登录表单的配置一致。
- 最后的`csrf().disable()`表示禁用`CSRF防御功能`，`Spring Security`自带了`CSRF`防御机制,但是我们这里为了测试方便,先将`CSRF`防御机制关闭,后续将会详细介绍`CSRF`攻击与防御问题。



#### 配置细节



当然，前面的配置比较粗糙，这里还有一些配置的细节需要和读者分享一下。
在前面的配置中，我们用`defaultSuccessUrl`表示用户登录成功后的跳转地址，用`failureUrl`表示用户登录失败后的跳转地址。关于登录成功和登录失败，除了这两个方法可以配置之外，还有另外两个方法也可以配置。



##### 登陆成功



当用户登录成功之后，除了`defaultSuccessUnl` 方法可以实现登录成功后的跳转之外，`successForwardUrl`也可以实现登录成功后的跳转

```java
// .successForwardUrl("/")
.defaultSuccessUrl("/", false)
```

###### `defaultSuccessUrl` 和 `successForwardUrl`的区别



- `defaultSuccessUrl`表示当用户登录成功之后，会自动重定向到登录之前的地址上，如果用户本身就是直接访问的登录页面，则登录成功后就会重定向到`defaultSuccessUrl`指定的页面中。例如，用户在未认证的情况下，访问了`hello`页面，此时会自动重定向到登录页面，当用户登录成功后，就会自动重定向到`/hello`页面; 而用户如果一开始就访问登录页面，则登录成功后就会自动重定向到`defaulItSuccessUrl`所指定的页面中。
- `successForwardUrl`则不会考虑用户之前的访问地址，只要用户登录成功，就会通过服务器端跳转到`successForwardUrl`所指定的页面。
- `defaultSuccessUrl`有一个重载方法，如果重载方法的第二个参数传入`true`，则`defaultSuccessUrl`的效果与`successForwardUrl`类似，即不考虑用户之前的访问地址，只要登录成功，就重定向到`defaultSuccessUrl`所指定的页面。不同之处在于，`defaultSuccessUrl`是通过重定向实现的跳转（客户端跳转)，而`successForwardUrl`则是通过服务器端跳转实现的。

###### 相关源码简单分析

无论是`defaultSuccessUrl`还是`successForwardUrl`,最终所配置的都是`AuthenticationSuccessHandler`接口的实例。
`Spring Security`中专门提供了`AuthenticationSuccessHandler`接口用来处理登录成功事项:

```java
public interface AuthenticationSuccessHandler {
	default void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, FilterChain chain,
			Authentication authentication) throws IOException, ServletException {
		onAuthenticationSuccess(request, response, authentication);
		chain.doFilter(request, response);
	}

	void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
			Authentication authentication) throws IOException, ServletException;
}

```

由上述代码可以看到，`AuthenticationSuccessHandler`接口中一共定义了两个方法，其中一个是 `default`方法，此方法是`Spring Security 5.2`开始加入进来的，在处理特定的认证请求`Authentication Filter`中会用到; 另外一个非 `default`方法，则用来处理登录成功的具体事项，其中`request`和`response`参数好理解，`authentication`参数保存了登录成功的用户信息。我们将在后面的章节中详细介绍 `authentication`参数。



![image-20221114030734539](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140307647.png)



这个接口的函数超级简单

![image-20221114030913206](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140309293.png)



你在用户认证成功之后, 就会调用上面的那个函数, 紧接着上面的默认函数会调用下面的函数, 该函数是个接口, 将会有实现类



`AuthenticationSuccessHandler`接口共有三个实现类, 如图所示

![image-20221113191332026](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blogimage-20221113191332026.png)



- `ForwardAuthenticationSuccessHandler`

![image-20221114031131230](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140311357.png)

成功就转发



- `SavedRequestAwareAuthenticationSuccessHandler`

![image-20221114031233549](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140312669.png)



`SavedRequestAwareAuthenticationSuccessHandler` 在 `SimpleUrlAuthenticationSuccessHandler` 的基础上增加了请求缓存的功能，可以记录之前请求的地址，进而在登录成功后重定向到一开始访问的地址。

![image-20221114032000138](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140320251.png)



- `SimpleUrlAuthenticationSuccessHandler`

![image-20221114031804364](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140318471.png)

这个是默认的, 如果你没有配置任何相关配置时, 将会使用它



![image-20221114031852842](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140318977.png)



我们来重点分析`SavedRequestAwareAuthenticationSuccessHandler`和 `ForwardAuthenticationSuccessHandler`的实现。





当通过`defaultSuccessUrl`来设置登录成功后重定向的地址时，实际上对应的实现类就是`SavedRequestAwareAuthenticationSuccessHandler`，由于该类的源码比较长，这里列出来一部分核心代码:



```java
public class SavedRequestAwareAuthenticationSuccessHandler extends SimpleUrlAuthenticationSuccessHandler {

	protected final Log logger = LogFactory.getLog(this.getClass());

	private RequestCache requestCache = new HttpSessionRequestCache();

	@Override
	public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response,
			Authentication authentication) throws ServletException, IOException {
        // 从缓存中拿请求, 但是没有, 说明用户在登录之前没有访问的地址
		SavedRequest savedRequest = this.requestCache.getRequest(request, response);
		if (savedRequest == null) {
            // 走SimpleUrlAuthenticationSuccessHandler默认重定向地址 
			super.onAuthenticationSuccess(request, response, authentication);
			return;
		}
        // 拿到请求 ?target=/hello 参数的 /hello 
		String targetUrlParameter = getTargetUrlParameter();
        // 如果使用默认的targetUrl, 则targetUrlParameter设置无意义
        // 还是和前面一样, 直接走SimpleUrlAuthenticationSuccessHandler默认重定向地址
		if (isAlwaysUseDefaultTargetUrl()
				|| (targetUrlParameter != null && StringUtils.hasText(request.getParameter(targetUrlParameter)))) {
			this.requestCache.removeRequest(request, response);
			super.onAuthenticationSuccess(request, response, authentication);
			return;
		}
		clearAuthenticationAttributes(request);
		// Use the DefaultSavedRequest URL
		String targetUrl = savedRequest.getRedirectUrl();
		getRedirectStrategy().sendRedirect(request, response, targetUrl);
	}

	public void setRequestCache(RequestCache requestCache) {
		this.requestCache = requestCache;
	}

}

```



- `String targetUrlParameter = getTargetUrlParameter();`
  - 接下来会获取一个`targetUrlParameter`，这个是用户显式指定的、希望登录成功后重定向的地址，例如用户发送的登录请求是`http:/localhost:8080/doLogin?target=/hello`，这就表示当用户登录成功之后，希望自动重定向到`/hello`这个接口。`getTargetUrlParameter`就是要获取重定向地址参数的`key`，也就是上面的`target`，拿到`target`之后，就可以获取到重定向地址了。完整逻辑看下图
  - ![image-20221114033424360](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140334498.png)

如果前面的条件都不满足，那么最终会从缓存请求`savedRequest` 中获取重定向地址，然后进行重定向操作。如下图:

![image-20221114033632889](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140336993.png)



整体逻辑非常简单



看这段代码我们可以自定义一个

```java
public final T defaultSuccessUrl(String defaultSuccessUrl, boolean alwaysUse) {
   SavedRequestAwareAuthenticationSuccessHandler handler = new SavedRequestAwareAuthenticationSuccessHandler();
   handler.setDefaultTargetUrl(defaultSuccessUrl);
   handler.setAlwaysUseDefaultTargetUrl(alwaysUse);
   this.defaultSuccessHandler = handler;
   return successHandler(handler);
}
```



```java
/**
 * 当然实际开发中不会这么用
 * @return
 */
SavedRequestAwareAuthenticationSuccessHandler successHandler() {
   SavedRequestAwareAuthenticationSuccessHandler savedRequestAwareAuthenticationSuccessHandler = new SavedRequestAwareAuthenticationSuccessHandler();
   savedRequestAwareAuthenticationSuccessHandler.setDefaultTargetUrl("/index");
   savedRequestAwareAuthenticationSuccessHandler.setTargetUrlParameter("target");
   return savedRequestAwareAuthenticationSuccessHandler;
}
```



或者效仿这个

```java
public void onAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication) throws ServletException, IOException {
    SavedRequest savedRequest = this.requestCache.getRequest(request, response);
    if (savedRequest == null) {
        super.onAuthenticationSuccess(request, response, authentication);
    } else {
        String targetUrlParameter = this.getTargetUrlParameter();
        if (!this.isAlwaysUseDefaultTargetUrl() && (targetUrlParameter == null || !StringUtils.hasText(request.getParameter(targetUrlParameter)))) {
            this.clearAuthenticationAttributes(request);
            String targetUrl = savedRequest.getRedirectUrl();
            this.getRedirectStrategy().sendRedirect(request, response, targetUrl);
        } else {
            this.requestCache.removeRequest(request, response);
            super.onAuthenticationSuccess(request, response, authentication);
        }
    }
}
```

实现一个自定义的前后端分离的项目

```java
.successHandler((request, response, authentication) -> {
   HashMap<String, Object> retHashMap = new HashMap<>();
   retHashMap.put("msg", "登录成功");
   retHashMap.put("status", HttpStatus.OK.value());
   retHashMap.put("authentication", authentication);
   response.setContentType(MediaType.APPLICATION_JSON_UTF8_VALUE);
   String s = objectMapper.writeValueAsString(retHashMap);
   response.getWriter().write(s);
})
```



##### 登录失败



```java
@Bean
public SecurityFilterChain securityWebFilterChain(HttpSecurity httpSecurity, ObjectMapper objectMapper) throws Exception {
    return httpSecurity.authorizeHttpRequests()
        .anyRequest()
        .authenticated()
        .and()
        .formLogin()
        .loginPage("/login")
        .省略 ...
        .failureUrl("/login") // 登录失败
        .permitAll()
        .and()
        .build();
}

```



`.failureUrl("/login")` 这种是重定向, 无法携带错误信息



可以改成转发



```java
.failureForwardUrl("/login") // 转发, 可以携带错误信息
```





###### 源码简单分析



```java
public class ForwardAuthenticationFailureHandler implements AuthenticationFailureHandler {

	private final String forwardUrl;
    
    
	public ForwardAuthenticationFailureHandler(String forwardUrl) {
		Assert.isTrue(UrlUtils.isValidRedirectUrl(forwardUrl), () -> "'" + forwardUrl + "' is not a valid forward URL");
        // 设置转发地址
		this.forwardUrl = forwardUrl;
	}

	@Override
	public void onAuthenticationFailure(HttpServletRequest request, HttpServletResponse response,
			AuthenticationException exception) throws IOException, ServletException {
        // 设置错误信息 key = "SPRING_SECURITY_LAST_EXCEPTION" value = 异常
		request.setAttribute(WebAttributes.AUTHENTICATION_EXCEPTION, exception);
        // 转发地址
		request.getRequestDispatcher(this.forwardUrl).forward(request, response);
	}

}
```



注意看, 他的接口`AuthenticationFailureHandler`



![image-20221114040945454](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140409564.png)



- `SimpleUrlAuthenticationFailureHandler` 默认的处理逻辑就是通过重定向跳转到登录页面，当然也可以通过配置`forwardToDestination`属性将重定向改为服务器端跳转，`failureUrl`方法的底层实现逻辑就是`SimpleUrlAuthenticationFailureHandler`。
- `ExceptionMappingAuthenticationFailureHandler`可以实现根据不同的异常类型，映射到不同的路径。
- `ForwardAuthenticationFailureHandler`表示通过服务器端跳转来重新回到登录页面，`failureForwardUrl`方法的底层实现逻辑就是`ForwardAuthenticationFailureHandler`。
- `AuthenticationEntryPointFailureHandler`是`Spring Security 5.2`新引进的处理类，可以通过`AuthenticationEntryPoint`来处理登录异常。
- `DelegatingAuthenticationFailureHandler` 可以实现为不同的异常类型配置不同的登录失败处理回调。



> 源码就不分析了, 记得转发也可以设置前后端分析, 基本代码和重定向那边一致



##### 注销登录



![image-20221114042414165](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140424284.png)



- 通过.logout(方法开启注销登录配置。
- logoutUrl指定了注销登录请求地址，默认是GET请求，路径为/logout。
- invalidateHttpSession表示是否使session失效，默认为true。
- clearAuthentication表示是否清除认证信息，默认为true。(5)logoutSuccessUrl表示注销登录后的跳转地址。



设置多个注销登录地址

```java
.logoutRequestMatcher(new OrRequestMatcher(new AntPathRequestMatcher("/logout1", "GET"), new AntPathRequestMatcher("logout2", "GET"))) // 设置多个推出登录地址
```



## 登录用户数据获取



登录成功之后，在后续的业务逻辑中，开发者可能还需要获取登录成功的用户对象，如果不使用任何安全管理框架，那么可以将用户信息保存在`HtpSession` 中，以后需要的时候直接从 `HttpSession`中获取数据。在 Spring Security中，用户登录信息本质上还是保存在`HttpSession`中，但是为了方便使用，Spring Security对`HtpSession`中的用户信息进行了封装，封装之后，开发者若再想获取用户登录数据就会有两种不同的思路:
(1）从 `SecurityContextHolder`中获取。
(2）从当前请求对象中获取。

这里列出来的两种方式是主流的做法，开发者也可以使用一些非主流的方式获取登录成功后的用户信息，例如直接从`HttpSession` 中获取用户登录数据。
无论是哪种获取方式，都离不开一个重要的对象: `Authentication`。在Spring Security 中，`Authentication`对象主要有两方面的功能:

(1）作为`AuthenticationManager` 的输入参数，提供用户身份认证的凭证，当它作为一个输入参数时，它的`isAuthenticated`方法返回`false`，表示用户还未认证。
(2)代表已经经过身份认证的用户,此时的`Authentication`可以从`SecurityContext`中获取。



一个`Authentication`对象主要包含三个方面的信息:

(1) `principal`:定义认证的用户。如果用户使用用户名/密码的方式登录，`principal` 通常就是一个`UserDetails`对象。
(2) `credentials`:登录凭证，一般就是指密码。当用户登录成功之后，登录凭证会被自动擦除，以防止泄漏。
(3）`authorities`:用户被授予的权限信息。



Java中本身提供了`Principal` 接口用来描述认证主体，`Principal`可以代表一个公司、个人或者`登录ID`。Spring Security中定义了`Authentication`接口用来规范登录用户信息，`Authentication`继承自`Principal`:



```java
public interface Authentication extends Principal, Serializable {
    
	Collection<? extends GrantedAuthority> getAuthorities();
	
	Object getCredentials();
	
	Object getDetails();
	
	Object getPrincipal();
	
	boolean isAuthenticated();
    
	void setAuthenticated(boolean isAuthenticated) throws IllegalArgumentException;

}

```



- `getAuthorities`方法:用来获取用户权限。
- `getCredentials` 方法:用来获取用户凭证，一般来说就是密码。
- `getDetails`方法:用来获取用户的详细信息，可能是当前的请求之类。
- `getPrincipal`方法:用来获取当前用户信息，可能是一个用户名，也可能是一个用户对象。
- `isAuthenticated`方法:当前用户是否认证成功。



![image-20221114045647861](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140456000.png)





不同的认证方式有不同的`Authentication`对象

![image-20221114050140666](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211140501798.png)

- `AbstractAuthenticationToken`:该类实现了`Authentication`和 `CredentialsContainer`两个接口,在`AbstractAuthenticationToken` 中对`Authentication` 接口定义的各个数据获取方法进行了实现，`CredentialsContainer`则提供了登录凭证擦除方法。一般在登录成功后，为了防止用户信息泄漏，可以将登录凭证（例如密码）擦除。
- `RememberMeAuthenticationToken`:如果用户使用`RememberMe`的方式登录，登录信息将封装在`RememberMeAuthenticationToken` 中。
- `TestingAuthenticationToken`:单元测试时封装的用户对象。
- `AnonymousAuthenticationToken`:匿名登录时封装的用户对象。
- `RunAsUserToken`:替换验证身份时封装的用户对象。
- `UsernamePasswordAuthenticationToken`:表单登录时封装的用户对象。
- `JaasAuthenticationToken`:`JAAS`认证时封装的用户对象。
- `PreAuthenticatedAuthenticationToken`: `Pre-Authentication`场景下封装的用户对象。



在这些`Authentication`的实例中，最常用的有两个:`UsernamePasswordAuthenticationToken`和`RememberMeAuthenticationToken`。在前面中的案例对应的用户认证对象就是`UsernamePasswordAuthenticationToken`。
了解了`Authentication`对象之后，接下来我们来看一下如何在登录成功后获取用户登录信息，即 `Authentication`对象。



### 修改SecurityContextHolder存储的位置



```java
@RestController
@Slf4j
public class UserController {
	
	@GetMapping("user")
	public void userInfo() {
		// 这个对象绑定在 ThreadLocal
		Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
		String name = authentication.getName();
		Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
		System.err.println("username: " + name);
		System.err.println("authorities: " + authorities);
	}
	
}
```



首先在 `SecurityContextHolder`中存放的是`SecurityContext`，`SecurityContextHolder` 中定义了三种不同的数据存储策略，这实际上是一种典型的策略模式:
(1）`MODE_THREADLOCAL`:这种存放策略是将`SecurityContext`存放在`ThreadLocal`中，大家知道`ThreadLocal`的特点是在哪个线程中存储就要在哪个线程中读取，这其实非常适合Web 应用，因为在默认情况下，一个请求无论经过多少`Filter`到达 `Servlet`，都是由一个线程来处理的。这也是`SecurityContextHolder` 的默认存储策略，这种存储策略意味着如果在具体的业务处理代码中，开启了子线程，在子线程中去获取登录用户数据，就会获取不到。
(2)`MODE_INHERITABLETHREADLOCAL`:这种存储模式适用于多线程环境，如果希望在子线程中也能够获取到登录用户数据，那么可以使用这种存储模式。
(3）`MODE_GLOBAL`:这种存储模式实际上是将数据保存在一个静态变量中，在 `JavaWeb`开发中，这种模式很少使用到。



`Spring Security` 中定义了`SecurityContextHolderStrategy`接口用来规范存储策略中的方法，我们来看一下:

```java
public interface SecurityContextHolderStrategy {

	// 删除当前上下文
	void clearContext();

	// 获取当前上下文
	SecurityContext getContext();

	// 设置当前上下文
	void setContext(SecurityContext context);

    // 创建一个新的, 空的上下文实现, 供SecurityContextRepository实现在首次创建新上下文时使用。
	SecurityContext createEmptyContext();

}

```



有4个实现类

![image-20221114150030634](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211141500812.png)

![image-20221114150301372](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211141503475.png)



```java
final class ThreadLocalSecurityContextHolderStrategy implements SecurityContextHolderStrategy {
	// 存储状态, 更线程绑定
	private static final ThreadLocal<SecurityContext> contextHolder = new ThreadLocal<>();

	@Override
	public void clearContext() {
		contextHolder.remove();
	}

	@Override
	public SecurityContext getContext() {
		SecurityContext ctx = contextHolder.get();
		if (ctx == null) {
			ctx = createEmptyContext();
			contextHolder.set(ctx);
		}
		return ctx;
	}

	@Override
	public void setContext(SecurityContext context) {
		Assert.notNull(context, "Only non-null SecurityContext instances are permitted");
		contextHolder.set(context);
	}

	@Override
	public SecurityContext createEmptyContext() {
		return new SecurityContextImpl();
	}

}
```



这些都是非常简单的代码, 就不介绍了

```java
final class InheritableThreadLocalSecurityContextHolderStrategy implements SecurityContextHolderStrategy {

	private static final ThreadLocal<SecurityContext> contextHolder = new InheritableThreadLocal<>();
}
```



跟上面唯一的区别在于 `ThreadLocal`和`InheritableThreadLocal`



`InheritableThreadLocal`非常简单



该对象扩展了 `ThreadLocal`, 提供了从父线程到子线程的值继承

当子线程被创建, 此时子线程将会获得所有并初始化继承的父线程有的ThreadLocal变量的值

通常, 子线程的值将会和父线程相同, 然而, 子线程的值可以通过重写在类中的childValue函数变成父类的任意方法

当变量中维护的每线程属性（例如，用户ID，事务ID）必须自动传输到创建的任何子线程时，可继承的线程局部变量优先于普通线程局部变量。
注意：在创建新线程期间，可以选择不接收可继承线程局部变量的初始值。



最后

![image-20221115011402986](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211150114152.png)



就更简单了, 直接使用一个静态变量让多线程共享使用



```java
public class SecurityContextHolder {

	public static final String MODE_THREADLOCAL = "MODE_THREADLOCAL";

	public static final String MODE_INHERITABLETHREADLOCAL = "MODE_INHERITABLETHREADLOCAL";

	public static final String MODE_GLOBAL = "MODE_GLOBAL";

	private static final String MODE_PRE_INITIALIZED = "MODE_PRE_INITIALIZED";

	public static final String SYSTEM_PROPERTY = "spring.security.strategy";

	private static String strategyName = System.getProperty(SYSTEM_PROPERTY);

	private static SecurityContextHolderStrategy strategy;

	private static int initializeCount = 0;

	static {
		initialize();
	}

	private static void initialize() {
		initializeStrategy();
		initializeCount++;
	}

	private static void initializeStrategy() {
		if (MODE_PRE_INITIALIZED.equals(strategyName)) {
			Assert.state(strategy != null, "When using " + MODE_PRE_INITIALIZED
					+ ", setContextHolderStrategy must be called with the fully constructed strategy");
			return;
		}
		if (!StringUtils.hasText(strategyName)) {
			// Set default
			strategyName = MODE_THREADLOCAL;
		}
		if (strategyName.equals(MODE_THREADLOCAL)) {
			strategy = new ThreadLocalSecurityContextHolderStrategy();
			return;
		}
		if (strategyName.equals(MODE_INHERITABLETHREADLOCAL)) {
			strategy = new InheritableThreadLocalSecurityContextHolderStrategy();
			return;
		}
		if (strategyName.equals(MODE_GLOBAL)) {
			strategy = new GlobalSecurityContextHolderStrategy();
			return;
		}
		// Try to load a custom strategy
		try {
			Class<?> clazz = Class.forName(strategyName);
			Constructor<?> customStrategy = clazz.getConstructor();
			strategy = (SecurityContextHolderStrategy) customStrategy.newInstance();
		}
		catch (Exception ex) {
			ReflectionUtils.handleReflectionException(ex);
		}
	}

	
	public static void clearContext() {
		strategy.clearContext();
	}

	
	public static SecurityContext getContext() {
		return strategy.getContext();
	}

	
	public static int getInitializeCount() {
		return initializeCount;
	}

	
	public static void setContext(SecurityContext context) {
		strategy.setContext(context);
	}

	
	public static void setStrategyName(String strategyName) {
		SecurityContextHolder.strategyName = strategyName;
		initialize();
	}

	
	public static void setContextHolderStrategy(SecurityContextHolderStrategy strategy) {
		Assert.notNull(strategy, "securityContextHolderStrategy cannot be null");
		SecurityContextHolder.strategyName = MODE_PRE_INITIALIZED;
		SecurityContextHolder.strategy = strategy;
		initialize();
	}

	
	public static SecurityContextHolderStrategy getContextHolderStrategy() {
		return strategy;
	}

	
	public static SecurityContext createEmptyContext() {
		return strategy.createEmptyContext();
	}

	@Override
	public String toString() {
		return "SecurityContextHolder[strategy='" + strategy.getClass().getSimpleName() + "'; initializeCount="
				+ initializeCount + "]";
	}

}
```





从这段源码中可以看到，`SecurityContextHolder`定义了三个静态常量用来描述三种不同的存储策略;存储策略`strategy` 会在静态代码块中进行初始化，根据不同的`strategyName`初始化不同的存储策略; `strategyName`变量表示目前正在使用的存储策略，**开发者可以通过配置系统变量或者调用`setStrategyName`来修改`SecurityContextHolder` 中的存储策略**，调用`setStrategyName`后会重新初始化 `strategy`。
默认情况下，如果开发者试图从子线程中获取当前登录用户数据，就会获取失败，代码如下:



```java
@RestController
@Slf4j
public class UserController {
	
	@GetMapping("user")
	public void userInfo() {
		// 这个对象绑定在 ThreadLocal
		Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
		String name = authentication.getName();
		Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
		System.err.println("主线程: username = " + name);
		System.err.println("主线程: authorities = " + authorities);
		new Thread(() -> {
			Authentication authentication1 = SecurityContextHolder.getContext().getAuthentication();
			if (authentication1 == null) {
				System.out.println(Thread.currentThread().getName() + ": 获得用户信息失败");
				return;
			}
			String name1 = authentication1.getName();
			Collection<? extends GrantedAuthority> authorities1 = authentication.getAuthorities();
			System.err.println(Thread.currentThread().getName() + ": username: " + name1);
			System.err.println(Thread.currentThread().getName() + ": authorities: " + authorities1);
		}, "子线程").start();
	}
	
}
```



```sh
主线程: username = user
主线程: authorities = []
子线程: 获得用户信息失败
```



设置多线程ThreadLocal继承策略

```java
@SpringBootApplication
public class FormLoginApplication {
   
   public static void main(String[] args) throws Exception {
      System.setProperty(SecurityContextHolder.SYSTEM_PROPERTY, SecurityContextHolder.MODE_INHERITABLETHREADLOCAL); // 设置 SecurityContextHolder 模式
      SpringApplication.run(FormLoginApplication.class, args);
   }
   
}
```



![image-20221115012656176](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211150126252.png)

### SecurityContextPersistenceFilter(已弃用)





使用在请求之前所配置的`SecurityContextRepository`获取的信息去填充`SecurityContextHolder`

![image-20221115021029092](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211150210196.png)

```java
public interface SecurityContextRepository {
   
    // 已被弃用, 使用下面的那个default Supplier<SecurityContext> loadContext(HttpServletRequest request)
   @Deprecated
   SecurityContext loadContext(HttpRequestResponseHolder requestResponseHolder);
   
   default Supplier<SecurityContext> loadContext(HttpServletRequest request) {
      return SingletonSupplier.of(() -> loadContext(new HttpRequestResponseHolder(request, null)));
   }
   
   void saveContext(SecurityContext context, HttpServletRequest request, HttpServletResponse response);
   
   boolean containsContext(HttpServletRequest request);
}
```

默认它使用`HttpSessionSecurityContextRepository `, 有关 `HttpSession` 相关配置选项的信息，请参阅此类。

![image-20221115020400589](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211150204707.png)

该过滤器只会在每一个`request`请求执行一次, 以解析`servlet`容器（特别是 `Weblogic`）的兼容问题

过滤器必须在任何认证处理机制前执行

认证处理机制(例如: Basic, cas 处理过滤器等)期望`SecurityContextHolder`在他们执行时包含有效的`SecurityContext`

这本质上是就`HttpSessionContextIntegrationFilter` 的重构过程, 以委托存储问题给单独的策略, 从而允许在请求之间维护安全上下文方式进行更多的自定义

`forceEagerSessionCreation` 属性将被用于确保`session`总是在过滤器链执行之前可用(默认是`false`, 他是不推荐 且密集的资源)

该类已弃用, 现在使用`SecurityContextHolderFilter`



整体上来说，`SecurityContextPersistenceFilter`主要做两件事情: 

- 当一个请求到来时，从`HttpSession`中获取`SecurityContext`并存入`SecurityContextHolder`中，这样在同一个请求的后续处理过程中，开发者始终可以通过`SecurityContextHolder`获取到当前登录用户信息。

- 当一个请求处理完毕时，从 `SecurityContextHolder` 中获取 `SecurityContext`并存入`HttpSession`中（主要针对异步`Servlet`），方便下一个请求到来时，再从`HttpSession`中拿出来使用，同时擦除`SecurityContextHolder` 中的登录用户信息。

  > 在`SecurityContextPersistenceFilter`过滤器中，当一个请求处理完毕时，从`SecurityContextHolder`中获取`SecurityContext` 存入`HtpSession`中,这一步的操作主要是针对异步`Servlet`。如果不是异步`Servlet`,在响应提交时,就会将`SecurityContext`保存到`HtpSession`中了，而不会等到在`SecurityContextPersistenceFilter`过滤器中再去存储。



```java
@Deprecated
public class SecurityContextPersistenceFilter extends GenericFilterBean {

	static final String FILTER_APPLIED = "__spring_security_scpf_applied";

	private SecurityContextRepository repo;

	private boolean forceEagerSessionCreation = false;

	public SecurityContextPersistenceFilter() {
		this(new HttpSessionSecurityContextRepository());
	}

	public SecurityContextPersistenceFilter(SecurityContextRepository repo) {
		this.repo = repo;
	}

	@Override
	public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
			throws IOException, ServletException {
		doFilter((HttpServletRequest) request, (HttpServletResponse) response, chain);
	}

	private void doFilter(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
			throws IOException, ServletException {
		// ensure that filter is only applied once per request
		if (request.getAttribute(FILTER_APPLIED) != null) {
			chain.doFilter(request, response);
			return;
		}
		request.setAttribute(FILTER_APPLIED, Boolean.TRUE);
		if (this.forceEagerSessionCreation) {
			HttpSession session = request.getSession();
			if (this.logger.isDebugEnabled() && session.isNew()) {
				this.logger.debug(LogMessage.format("Created session %s eagerly", session.getId()));
			}
		}
		HttpRequestResponseHolder holder = new HttpRequestResponseHolder(request, response);
		SecurityContext contextBeforeChainExecution = this.repo.loadContext(holder);
		try {
			SecurityContextHolder.setContext(contextBeforeChainExecution);
			if (contextBeforeChainExecution.getAuthentication() == null) {
				logger.debug("Set SecurityContextHolder to empty SecurityContext");
			}
			else {
				if (this.logger.isDebugEnabled()) {
					this.logger
							.debug(LogMessage.format("Set SecurityContextHolder to %s", contextBeforeChainExecution));
				}
			}
			chain.doFilter(holder.getRequest(), holder.getResponse());
		}
		finally {
			SecurityContext contextAfterChainExecution = SecurityContextHolder.getContext();
			// Crucial removal of SecurityContextHolder contents before anything else.
			SecurityContextHolder.clearContext();
			this.repo.saveContext(contextAfterChainExecution, holder.getRequest(), holder.getResponse());
			request.removeAttribute(FILTER_APPLIED);
			this.logger.debug("Cleared SecurityContextHolder to complete request");
		}
	}

	public void setForceEagerSessionCreation(boolean forceEagerSessionCreation) {
		this.forceEagerSessionCreation = forceEagerSessionCreation;
	}

}

```



但该类已被弃用, 现在使用



```java
public class SecurityContextHolderFilter extends OncePerRequestFilter {

	private final SecurityContextRepository securityContextRepository;

	private boolean shouldNotFilterErrorDispatch;

	/**
	 * Creates a new instance.
	 * @param securityContextRepository the repository to use. Cannot be null.
	 */
	public SecurityContextHolderFilter(SecurityContextRepository securityContextRepository) {
		Assert.notNull(securityContextRepository, "securityContextRepository cannot be null");
		this.securityContextRepository = securityContextRepository;
	}

	@Override
	protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
			throws ServletException, IOException {
        // 读取SecurityContext
		SecurityContext securityContext = this.securityContextRepository.loadContext(request).get();
		try {
            // 存储到 SecurityContextHolder
			SecurityContextHolder.setContext(securityContext);
			filterChain.doFilter(request, response);
		}
		finally {
			SecurityContextHolder.clearContext();
		}
	}

	@Override
	protected boolean shouldNotFilterErrorDispatch() {
		return this.shouldNotFilterErrorDispatch;
	}
	
	public void setShouldNotFilterErrorDispatch(boolean shouldNotFilterErrorDispatch) {
		this.shouldNotFilterErrorDispatch = shouldNotFilterErrorDispatch;
	}

}
```



他们有个通用的属性: `SecurityContextRepository` 

该属性前面也看过了, 主要使用 `HttpSessionSecurityContextRepository `作为实现类实体用于增删改查`SecurityContext`



```java
@Override
public void saveContext(SecurityContext context, HttpServletRequest request, HttpServletResponse response) {
    SaveContextOnUpdateOrErrorResponseWrapper responseWrapper = WebUtils.getNativeResponse(response,
                                                                                           SaveContextOnUpdateOrErrorResponseWrapper.class);
    if (responseWrapper == null) {
        // 获得session
        boolean httpSessionExists = request.getSession(false) != null;
        // 创建SecurityContext
        SecurityContext initialContext = SecurityContextHolder.createEmptyContext();
        // 创建存储容器 其本质是一个HttpServletResponse
        responseWrapper = new SaveToSessionResponseWrapper(response, request, httpSessionExists, initialContext);
    }
    // 存储 SecurityContext 下面有代码截图
    responseWrapper.saveContext(context);
}
```



![image-20221115095326549](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211150953686.png)

如果拿不到`authentication` 则删除掉httpsession中的`authentication`

![image-20221115095204890](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211150952064.png)

如果`authentication`和`httpSession`都不是空的, 就保存

```java
httpSession.setAttribute(springSecurityContextKey, context);
```



保存到 key = ![image-20221115095542749](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211150955845.png)

的session中



> 其他源码就不看了, 基本上都是对`httpSession`的操作



## 从当前请求对象中获取



```java
@GetMapping("authentication")
@ResponseBody
public Authentication authentication(Authentication authentication) {
    return authentication;
}

@GetMapping("principal")
@ResponseBody
public Principal principal(Principal principal) {
    return principal;
}
```



这两都是一个的JSON:
![image-20221115101135403](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151011543.png)



学过springMVC都应该知道, `Controller`方法的参数都是由`HttpServletRequest`请求拿出来的

那他是什么时候存储到`HttpServletRequest`的?



![image-20221115102021918](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151020042.png)

看上面这三个函数 找到这三个函数的 spring security实现:

![image-20221115102248679](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151022808.png)



再看这三个函数:

![image-20221115102646943](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151026078.png)



找 SpringSecurity的实现类`HttpServlet3RequestFactory`的内部类`Servlet3SecurityContextHolderAwareRequestWrapper`:

```java
@Override
public void login(String username, String password) throws ServletException {
   if (isAuthenticated()) {
      throw new ServletException("Cannot perform login for '" + username + "' already authenticated as '"
            + getRemoteUser() + "'");
   }
   AuthenticationManager authManager = HttpServlet3RequestFactory.this.authenticationManager;
   if (authManager == null) {
      HttpServlet3RequestFactory.this.logger.debug(
            "authenticationManager is null, so allowing original HttpServletRequest to handle login");
      super.login(username, password);
      return;
   }
   Authentication authentication = getAuthentication(authManager, username, password);
   SecurityContext context = SecurityContextHolder.createEmptyContext();
   context.setAuthentication(authentication);
   SecurityContextHolder.setContext(context);
}

private Authentication getAuthentication(AuthenticationManager authManager, String username, String password)
      throws ServletException {
   try {
      UsernamePasswordAuthenticationToken authentication = UsernamePasswordAuthenticationToken
            .unauthenticated(username, password);
      Object details = HttpServlet3RequestFactory.this.authenticationDetailsSource.buildDetails(this);
      authentication.setDetails(details);
      return authManager.authenticate(authentication);
   }
   catch (AuthenticationException ex) {
      SecurityContextHolder.clearContext();
      throw new ServletException(ex.getMessage(), ex);
   }
}
```



看到这里我们就知道怎么使用 HttpServletRequest 了



```java
@GetMapping("information")
public String information(HttpServletRequest request) throws JsonProcessingException {
   Principal userPrincipal = request.getUserPrincipal();
   String remoteUser = request.getRemoteUser();
   boolean admin = request.isUserInRole("admin");
   List<Object> objectList = new ArrayList<>();
   objectList.add(userPrincipal);
   objectList.add(remoteUser);
   objectList.add(admin);
   return objectMapper.writeValueAsString(objectList);
}
```

![image-20221115104022282](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151040399.png)



前面我们直接将`Authentication`或者`Principal` 写到`Controller`参数中，实际上就是`SpringMVC`框架从`Servlet3SecurityContextHolderAwareRequestWrapper` 中提取的用户信息。
那么`Spring Security`是如何将默认的请求对象转化为`Servlet3SecurityContextHolderAwareRequestWrapper` 的呢?这就涉及`Spring Security`过滤器链中另外一个重要的过滤器——`SecurityContextHolderAwareRequestFilter`。
前面我们提到`Spring Security`过滤器中，有一个`SecurityContextHolderAwareRequestFilter`过滤器，该过滤器的主要作用就是对`HttpServletRequest`请求进行再包装，重写`HtpServletRequest` 中和安全管理相关的方法。`HtpServletRequest` 在整个请求过程中会被包装多次，每一次的包装都会给它增添新的功能，例如在经过 `SecurityContextPersistenceFilter`请求时就会对它进行包装。

![image-20221115104459115](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151044214.png)



本质上还是一个过滤器



![image-20221115104708878](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151047995.png)



`requestFactory`这个对象在这里被被创建

![image-20221115104857077](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151048208.png)



跟进`HttpServlet3RequestFactory`类

```java
@Override
public HttpServletRequest create(HttpServletRequest request, HttpServletResponse response) {
   return new Servlet3SecurityContextHolderAwareRequestWrapper(request, this.rolePrefix, response);
}
```



这个`Servlet3SecurityContextHolderAwareRequestWrapper`类再次见到了

最终在`Spring MVC` 的`ServletRequestMethodArgumentResolver#resolveArgument(Class<?>,HttpServletRequest)`方法中进行默认参数解析，自动解析出 `Principal`对象。开发者在`Controller`中既可以通过 `Principal`来接收参数，也可以通过`Authentication`对象来接收。



