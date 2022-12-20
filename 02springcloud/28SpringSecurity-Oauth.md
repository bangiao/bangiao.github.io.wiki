---
title: "28SpringSecurity-OAuth认证"
date: 2022-12-06 00:00:28
categories: "springcloud"
tags: 
  - SpringSecurity
  - 源码分析
  - 过滤器
  - 权限
  - OAuth
  - OAuth2
  - OAuth认证
  - 用户
  - 角色
  - 资源
  - 权限
  - github授权认证
  - gitee授权认证
  - 授权服务器
  - 资源服务器
  - JWT
  - redis
---

# `OAuth2`授权认证

> 前面我们使用spring security默认的配置, 配置了`gitee`的登录, 现在我们需要自定义一些类
>
> 但是在自定义之前我们还是需要搞明白流程和几个实体对象之间的关系, 否则还是一团乱麻



## 流程图



> 分为两个流程:
>
> 1. spring security生成 获取 `code` 的 `gitee` 地址
> 2. 登录`gitee`地址获取 `token` 的过程

![OAuth2创建获取code地址的过程](C:%5CUsers%5Czhazha%5CDesktop%5CSpringSecurity%E7%AC%94%E8%AE%B0%5C%E5%9B%BE%E7%89%87%5COAuth2%E5%88%9B%E5%BB%BA%E8%8E%B7%E5%8F%96code%E5%9C%B0%E5%9D%80%E7%9A%84%E8%BF%87%E7%A8%8B.png)



接着是获取 token 的过程.



首先你登陆账户后, gitee会把code发送给你, 所以下面流程刚开始就能够从request中拿到 code, 接着就是拿着 code 生成一个新的获取 token 的gitee地址, 然后访问该地址获取 access_token 和 refreshToken

![OAuth2获取token的过程](C:%5CUsers%5Czhazha%5CDesktop%5CSpringSecurity%E7%AC%94%E8%AE%B0%5C%E5%9B%BE%E7%89%87%5COAuth2%E8%8E%B7%E5%8F%96token%E7%9A%84%E8%BF%87%E7%A8%8B.png)



## 实体对象的作用



还有这些实体对象: 

![OAuth2认证实体对象](C:%5CUsers%5Czhazha%5CDesktop%5CSpringSecurity%E7%AC%94%E8%AE%B0%5C%E5%9B%BE%E7%89%87%5COAuth2%E8%AE%A4%E8%AF%81%E5%AE%9E%E4%BD%93%E5%AF%B9%E8%B1%A1.png)



### OAuth2AuthorizedClient



`OAuth2AuthorizedClient` is a representation of an Authorized Client. A client is considered to be authorized **客户被视为已授权** when the end-user (the Resource Owner) has granted authorization **已授予授权** to the client to access its protected resources.



`OAuth2AuthorizedClient` 是已授权客户端的代表



## 自定义配置



### 自定义`ClientRegistrationRepository`



我们在 `gitee` `app`上配置的回调地址如果是 `http://localhost:8080/callback`那么在本地客户端上也需要配置上这个地址 

![image-20221211200536459](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212131332754.png)

> 记得修改地址哦, 前面我们用了`http://localhost:8080/login/oauth2/code/gitee`, 现在改成`http://localhost:8080/callback`了
>
> `gitee`还能配置多个回调地址: 
>
> ![image-20221211200740972](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212131332756.png)

这个地址相当于我们的登录请求地址, 默认的`loginProcessingUrl`是`/login/oauth2/code/gitee`



默认情况下,  `http://localhost:8080/callback`请求会被当成普通请求, 只有修改`loginProcessingUrl`地址才能确保当前重定向到`http://localhost:8080/callback`地址时, 该请求会在`AbstractAuthenticationProcessingFilter#doFilter`方法中被认定为登录请求, 进而将请求交给`OAuth2LoginAuthenticationFilter#attemptAuthentication`方法去处理, 以完成登录操作.



我们可以自定义`ClientRegistrationRepository`:

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
   http.authorizeRequests()
         .anyRequest().authenticated()
         .and()
         .oauth2Login()
         .loginPage("/login")
         .loginProcessingUrl("/callback");
   return http.build();
}

/**
 * 自定义 ClientRegistrationRepository
 *
 * @return
 */
@Bean
public ClientRegistrationRepository clientRegistrationRepository() {
   return new InMemoryClientRegistrationRepository(giteeClientRegistration());
}

private static ClientRegistration giteeClientRegistration() {
   return ClientRegistration.withRegistrationId("gitee")
         .clientId("b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a")
         .clientSecret("6176e926f9ce31d1008e8339b6d3fad1849bf3f8124c692355ec6e07efa25241")
         .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
         .userNameAttributeName("name")
         .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
         .redirectUri("http://localhost:8080/callback")
         .scope("user_info")
         .authorizationUri("https://gitee.com/oauth/authorize")
         .tokenUri("https://gitee.com/oauth/token")
         .userInfoUri("https://gitee.com/api/v5/user")
         .clientName("gitee")
         .build();
}
```



### 自定义用户



默认情况下, spring security 读取的用户信息都是存储在`OAuth2User`



我们可以自定义实现一个entity

```java
@Data
public class GiteeOAuth2User implements OAuth2User {

   private List<GrantedAuthority> authorities = AuthorityUtils.createAuthorityList("ROLE_USER");
   private Map<String, Object> attributes;
   private String id;
   private String name;
   private String login;
   private String avatarUrl;
   private String email;

   @Override
   public <A> A getAttribute(String name) {
      return OAuth2User.super.getAttribute(name);
   }

   @Override
   public Map<String, Object> getAttributes() {
      if (this.attributes == null) {
         this.attributes = new HashMap<>();
         this.attributes.put("id", this.getId());
         this.attributes.put("name", this.getName());
         this.attributes.put("login", this.getLogin());
         this.attributes.put("email", this.getEmail());
      }
      return attributes;
   }

   @Override
   public Collection<? extends GrantedAuthority> getAuthorities() {
      return this.authorities;
   }

   @Override
   public String getName() {
      return this.name;
   }
}
```



```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
   http.authorizeRequests()
         .anyRequest().authenticated();

   http.oauth2Login()
         .userInfoEndpoint()
         .customUserType(GiteeOAuth2User.class, "gitee") // 已弃用的方法
         .and()
         .loginProcessingUrl("/callback");
   http.oauth2Client();
   return http.build();
}
```



底层根据`customUserType`配置的`GiteeOAuth2User`, 根据类型判断到底拿那个 `OAuth2UserService`

```java
OAuth2UserService<OAuth2UserRequest, OAuth2User> oauth2UserService = getOAuth2UserService();
OAuth2LoginAuthenticationProvider oauth2LoginAuthenticationProvider = new OAuth2LoginAuthenticationProvider(
      accessTokenResponseClient, oauth2UserService);
```



上面的代码我们拿到的是`CustomUserTypesOAuth2UserService`

![image-20221212014235335](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212131332757.png)



但你会发现, 走他们的方法会存在 `GiteeOAuth2User.avatarUrl`属性是空的

因为借助 `RestTemplate` 无法转换`avatar_url 和 avatarUrl`



我们可以自定义:

```java
http.oauth2Login()
      .userInfoEndpoint(userInfoEndpointConfig -> userInfoEndpointConfig.userService(userRequest -> {
         DefaultOAuth2UserService defaultOAuth2UserService = new DefaultOAuth2UserService();
         OAuth2User oAuth2User = defaultOAuth2UserService.loadUser(userRequest);
         Map<String, Object> attributes = oAuth2User.getAttributes();
         String jsonStr = JSONUtil.toJsonStr(attributes);
         return JSONUtil.toBean(jsonStr, GiteeOAuth2User.class);
      }))
      .loginProcessingUrl("/callback")
```

![image-20221212014711768](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212131332758.png)







# 授权服务器和资源服务器





