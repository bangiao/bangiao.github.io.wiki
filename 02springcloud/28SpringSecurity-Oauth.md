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
  - redis
---

# `OAuth2`授权认证

> 前面我们使用spring security默认的配置, 配置了`gitee`的登录, 现在我们需要自定义一些类
>
> 但是在自定义之前我们还是需要搞明白流程和几个实体对象之间的关系, 否则还是一团乱麻



## 小白说



### 重定向过程



> 小白: "有人说前一章节的源码分析流程特别的复杂。说句实在话，我看来也很复杂。小黑出来一下，看一下有没有什么更简单的办法。你要帮我们整理整理吗？"
>
> 小黑: "可以通过整个`OAuth`认证的过程。去找相对应的源码去查看看"
>
> 小黑: "分析源代码不能盲目查看，而是先要确定目标。你可以给出一些目标。"
>
> 小白: " `OAuth`认证也是认证的一个过程。在最终也是需要返回`Authentication`, 但是`OAuth`认证的`authentication`有一些独特的地方。"
>
> 小白: "比如说获取用户名。这里面`OAuth`认证里面所有的用户信息全部都是从各个不同的支持`OAuth`认证的授权服务器上获取的。所以在`authentication`里面可能会存在`map`结构。这个`map`这个说白了就是各个授权服务器上的用户信息。"
>
> 小白: "不同的授权服务器有不同的结构。这个map结构其实是一个妥协"
>
> 小白: "紧接着由于是`OAuth`认证，所以它有独特的`access token`机制和`refresh token`机制。所以我们需要有另外一个地方去保存这两个属性。最好是数据库等等。"
>
> 小白: "所以可以很明显的发现，我们需要如下步骤。"
>
> 小白: "第1个步骤是想办法从授权服务器获得`code`代码。这个步骤的目的主要是让服务器知道，你拥有获取`access token`和`refresh token`的权限, 当然这中间还需要而另外两个属性`clientId`跟`clientSecret`"
>
> 小白: "第2步是想办法从授权服务器拿到`access token`和 `refresh token`.(有些授权服务器没有`refresh token`不过没有关系。), 这个步骤主要是让 Spring security 知道自己已经认证，并且如果在`access token`过期时可以借助refresh token，刷新`access token`。"
>
> 小白: "第3步是想办法从授权服务器拿到用户信息。这个步骤主要就是这个用于存储`SecurityContextHolder`上下文的。"



> 小黑: "我们配置`oauth`认证的整个过程。首先我们需要在记载上配置好我们的网页地址和回调地址。并配置好需要提供的权限。这一部基本上没有什么源码分析。"
>
> 小黑: "接着我们的最终目的是什么？是拿到服务端或者说是授权服务器的`token`。如果是`OAuth`的授权码模式的话。过程比较复杂。需要`clientId`跟`clientSecret`。"
>
> 小黑: "我们的第1步是想要拿到code。也就是授权服务器提供的一个code代码。"
>
> 小黑: "那我们在我们的服务器端就要组合一个授权端的网页地址。服务端通过这个地址就能够拿到授权端的code代码。"
>
> 小白: "那授权端凭什么平白无故的给你一段code代码，让你去访问他的资源呢?"
>
> 小黑: "所以服务端需要事先去授权端注册登录并拿到两个编码`clientId`跟`clientSecret`, 这个编码的作用是告知授权端我的身份，我到底是谁? "

![image-20221223013727776](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646617.png)

> 小黑: "有了这code编码基本上是完成了80%。现在有一个问题就是授权端怎么给你提供这个code编码？"
>
> 小黑: " `OAuth`给出的方案是服务端给出一个重定向地址。让授权端回调，这个重定向地址并添加上code编码。在我们的服务端基本上达到了授权端的code编码了，这一步基本上完成。"
>
> 小白: "那对应着源码的哪一段呢？"
>
> 小黑: "过程其实也很简单， spring security提供了两个过滤器，一个过滤器用于重定向`OAuth2AuthorizationRequestRedirectFilter`，另一个过滤器用于登录`OAuth2LoginAuthenticationFilter`。"
>
> 小黑: "相对应的就是重定向和登录两个部分, 重定向非常简单。"
>
> 小黑: "从`application`的配置类上读取到从定向的URL。然后填充一下前面的`http://localhost:8080`和后面的`{registrationId}`。就完成重定向地址的组合了。"

![image-20221223020306807](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646618.png)

```
'{baseUrl}/login/oauth2/code/{registrationId}'
http://localhost:8080/login/oauth2/code/gitee
```

![image-20221223015446245](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646619.png)

> 小黑: "从地下地址已经组合完成了，接下来组合的是`gitee`地址。拿到下面的地址。"

![image-20221223020319583](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646620.png)

> 小黑: "将它组合成一个完整的地址，这些参数都是可以拿得到的。"

```sh
https://gitee.com/oauth/authorize?response_type=code&client_id=b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a&scope=user_info&state=3tnWcw3JotKtbXBDF8UkqPkZEcR4XgXDPQjEaWVnClk%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee
```

> 小黑: "紧接着应该就是重定向过程。"

```java
OAuth2AuthorizationRequest authorizationRequest = this.authorizationRequestResolver.resolve(request);
if (authorizationRequest != null) {
    // 重定向
   this.sendRedirectForAuthorization(request, response, authorizationRequest);
   return;
}
```

> 小黑: "从定向型还往`session`里面保存了一些数据。这段数据在获取code代码的之后就会被删除。说白了就是保存`OAuth2AuthorizationRequest`和删除`OAuth2AuthorizationRequest`，整个过程就在这里。"

```sh
HttpSessionOAuth2AuthorizationRequestRepository: 
key = org.springframework.security.oauth2.client.web.HttpSessionOAuth2AuthorizationRequestRepository.AUTHORIZATION_REQUEST
value = OAuth2AuthorizationRequest(的值)
```

![image-20221223020859051](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646621.png)

![image-20221223020937097](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646622.png)

![image-20221223021021305](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646623.png)

> 小黑: "到这里的话，第一是重定向的过程基本上完成了，剩下的就是用户去输入用户名密码获得`code`并组合获取`token`地址, 访问获取`token`的过程。"



### 获取code并访问token获取token和用户信息的过程



> 小白: "接下来应该就是拿到code代码之后，组装获取token代码的地址了。"
>
> 小黑: "是的，这个过程还是比较简单的。"
>
> 小黑: "首先第1步获得响应时候，肯定是获得`code`代码, 紧接着就是读取并删除`OAuth2AuthorizationRequest`对象。"

![image-20221223091355683](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646624.png)

> 小黑: "读取这个对象的作用有两个，第1个是获取`registrationId`, 进而获取`ClientRegistration`, 主要目的是判断`ClientRegistration`是否存在？ 第2个是组装`OAuth2LoginAuthenticationToken`, 但是这个新组装的对象并没有被认证，所以需要认证一下。`OAuth2LoginAuthenticationProvider`"
>
> 小黑: "在上面的认证器中还会继续调用另一个认证器`OAuth2AuthorizationCodeAuthenticationProvider`, 这个认证器才会真正的实行组合`token`和获取token的过程。"
>
> 小黑: "最后将获取的东西(`OAuth2AccessTokenResponse`对象)组装成`OAuth2AuthorizationCodeAuthenticationToken`对象。这个东西里面有`access token`和`refresh token`。并且还有他们对应的创建时间和过期时间。"
>
> 小黑: "紧接着就从`OAuth2AuthorizationCodeAuthenticationProvider`认证器回到了`OAuth2LoginAuthenticationProvider`认证器。"

![image-20221223094005949](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646625.png)

> 小白: "噢，那这个人前面`OAuth2AuthorizationCodeAuthenticationProvider`就已经拿到了`access token`和`refresh token`那现在步骤是非常简单了，那`OAuth2LoginAuthenticationProvider`到底拿来干什么的呢？"
>
> 小黑: "`OAuth2LoginAuthenticationProvider`这个认证器的第一个功能就是为了调用`OAuth2AuthorizationCodeAuthenticationProvider`认证器。"
>
> 小黑: "`OAuth2LoginAuthenticationProvider`同时还有另一个功能就是获取用户对象。所以还需要去组装`gitee`上的获取用户信息地址并访问他。"
>
> 小黑: "先获取`https://gitee.com/api/v5/user` 地址。然后访问获取个人信息地址，获得的数据存储在`ResponseEntity`对象中。里面数据基本上用map来存储的。"
>
> 小黑: "获取的数据全部存放在`OAuth2LoginAuthenticationToken`中。"

![image-20221223094054541](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646626.png)

> 小白: "这个对象应该比较重要，所有的`access token`和`refresh token`都有，并且还有**用户信息**。而且状态也从未认证变成已认证状态。"
>
> 小黑: "这个对象确实比较重要，就是应该算是认证器执行的最终结果吧。"
>
> 小黑: "请接着就回到了登录过滤器的地方。然后接着通过`AuthenticatedPrincipalOAuth2AuthorizedClientRepository`调用`JdbcOAuth2AuthorizedClientService`类，并保存两个对象`OAuth2AuthorizedClient`和`Authentication`"
>
> 小黑: "`JdbcOAuth2AuthorizedClientService`的接口是`OAuth2AuthorizedClientService`"

```sql
SELECT client_registration_id, principal_name, access_token_type, access_token_value, access_token_issued_at, access_token_expires_at, access_token_scopes, refresh_token_value, refresh_token_issued_at FROM oauth2_authorized_client WHERE client_registration_id = ? AND principal_name = ?
```

```sql
UPDATE oauth2_authorized_client SET access_token_type = ?, access_token_value = ?, access_token_issued_at = ?, access_token_expires_at = ?, access_token_scopes = ?, refresh_token_value = ?, refresh_token_issued_at = ? WHERE client_registration_id = ? AND principal_name = ?
```

> 小黑: "这个接口的实现类，做了一个我们所有curd程序员都会用的步骤。查询`oauth2_authorized_client`然后根据判断数据库中是否存在该条数据，进而判断到底是更新还是插入。"
>
> 小黑: "然后然后直接返回`Authentication`类型的对象。因为后续保存到`SecurityContextHolder`。"

![image-20221223095521830](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646627.png)

![image-20221223095715967](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646629.png)

> 小黑: "基本上所有的分析就这样完毕了。这里面还有很多细节没有讲，不过就这样就可以了。"





## 流程图



> 分为两个流程:
>
> 1. spring security生成 获取 `code` 的 `gitee` 地址
> 2. 登录`gitee`地址获取 `token` 的过程

![OAuth2创建获取code地址的过程](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646630.png)



接着是获取 token 的过程.



首先你登陆账户后, gitee会把code发送给你, 所以下面流程刚开始就能够从request中拿到 code, 接着就是拿着 code 生成一个新的获取 token 的gitee地址, 然后访问该地址获取 access_token 和 refreshToken

![OAuth2获取token的过程](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646631.png)



## 实体对象的作用



还有这些实体对象: 

![OAuth2认证实体对象](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251646632.png)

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









