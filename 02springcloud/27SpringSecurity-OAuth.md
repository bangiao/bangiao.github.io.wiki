---
title: "27SpringSecurity-OAuth认证"
date: 2022-12-06 00:00:00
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
---


# OAuth2简介

## 是什么?



**是目前最流行的授权机制，用来授权第三方应用，获取用户数据。**



**简单说，OAuth 就是一种授权机制。数据的所有者告诉系统，同意授权第三方应用进入系统，获取这些数据。系统从而产生一个短期的进入令牌（token），用来代替密码，供第三方应用使用。**



> qq授权登录, 微信授权登录, 微博授权登录, github授权登录等
>
> 以上这是都是它的落地实现



举个例子:

用户想通过QQ登录今日头条，那么今日头条就需要qq的账号密码, 这是不行的, 所以需要另外一种授权机制, 在qq的网站上登录, 然后告知今日头条部分数据(至少告知今日头条我这里登录成功了`token`), 这样今日头条就根据qq授权返回的信息登录今日头条, 等到下次, 再次访问今日头条后, 今日头条使用`token`代替qq的账号密码方式登录(一般不需要再次登录了, 只要验证`token`过期了没有)

> 这里讲到了 `token` , `token`一般是有过期时间的, 并且通过 `token` 能够拿到权限列表



## 令牌与密码的区别



令牌（token）与密码（password）的作用是一样的，都可以进入系统，但是有三点差异。

（1）**令牌是短期的，到期会自动失效，用户自己无法修改。**密码一般长期有效，用户不修改，就不会发生变化。

（2）**令牌可以被数据所有者撤销，会立即失效。**以上例而言，屋主可以随时取消快递员的令牌。密码一般不允许被他人撤销。

（3）**令牌有权限范围（scope），比如只能进小区的二号门。**对于网络服务来说，只读令牌就比读写令牌更安全。密码一般是完整权限。

上面这些设计，保证了令牌既可以让第三方应用获得权限，同时又随时可控，不会危及系统安全。这就是 OAuth 2.0 的优点。

注意，只要知道了令牌，就能进入系统。系统一般不会再次确认身份，所以**令牌必须保密，泄漏令牌与泄漏密码的后果是一样的。** 这也是为什么令牌的有效期，一般都设置得很短的原因。

OAuth 2.0 对于如何颁发令牌的细节，规定得非常详细。具体来说，一共分成四种授权类型（authorization grant），即四种颁发令牌的方式，适用于不同的互联网场景。

> 所以也需要关注到token的安全问题, 不要泄漏了, 不然就危险了



> **OAuth 的核心就是向第三方应用颁发令牌。**



# 四种授权模式

- 授权码（authorization-code）
- 隐藏式（implicit）
- 密码式（password）
- 客户端凭证（client credentials）



> 不管哪一种授权方式，第三方应用申请令牌之前，都必须先到系统备案，说明自己的身份，然后会拿到两个身份识别码：`客户端 ID（client ID）`和`客户端密钥（client secret）`。**这是为了防止令牌被滥用，没有备案过的第三方应用，是不会拿到令牌的。**



> 如果你做过微信授权登录一定会熟悉这个流程



## 第一种授权方式：授权码

**授权码（authorization code）方式，指的是第三方应用先申请一个授权码，然后再用该码获取令牌。**



下面以博客使用qq授权登录的过程为例

> 里面的qq网址不对应实际qq网址
>
> 下面才是qq授权的实际网址
>
> ```sh
> https://graph.qq.com/oauth2.0/show?which=Login&display=pc&response_type=code&client_id=112233445&redirect_uri=https%3A%2F%2Fwww.52pojie.cn%2Fconnect.php%3Fmod%3Dlogin%26op%3Dcallback%26referer%3Dindex.php&state=6d9aaa4d7b6777779d1a36b76c2ddddd&scope=get_user_info%2Cadd_share%2Cadd_t%2Cadd_pic_t%2Cget_repost_list
> ```





1. 博客提供一个网址给用户, 网址内容: 

   1. ```html
      https://qq.com/oauth/authorize?
        response_type=code&
        client_id=CLIENT_ID&
        redirect_uri=CALLBACK_URL&
        scope=read
      ```

   2. `response_type`: 告知服务端返回类型, 只能是 `code` 或者`token`, 如果是`code` 表明**采用授权码认证模式**

   3. `client_id`：因为认证服务器要知道是哪一个应用在请求授权，所以`client_id`就是**认证服务器给每个应用分配的id**

   4. `scope`：需要获得哪些授权，这个参数的值是由服务提供商定义的，不能随意填写, 这是只是只读

   5. `redirect_uri`：重定向地址, 这里是我们博客的地址, 而且会在博客地址后面添加授权码，让博客获取`code`授权码, 所以这里应该填写我们博客获得`code`的请求地址, 假设地址是: 

      1. ```http
         https://blog.com/callback?code=到时候qq那边给你填写code的具体值
         ```

2. 用户使用qq的账号密码在qq的授权网址上登录

3. qq授权用户返回 `code` 代码, 添加到上面的 `redirect_uri`地址后面https://blog.com/callback?code=AUTHORIZATION_CODE , 然后重定向到我们的博客网站上面

4. 博客服务器收到 code 授权码后, 请求新的请求去拿到 `token`

   1. ```html
      https://qq.com/oauth/token?
       client_id=CLIENT_ID&
       client_secret=CLIENT_SECRET&
       grant_type=authorization_code&
       code=AUTHORIZATION_CODE&
       redirect_uri=CALLBACK_URL
      ```

   2. 博客带着在qq上申请到的`client_id`和`client_secret`, `client_secret`就是认证服务器给 `client_id` 分配的密钥, 让认证服务器知道是我们博客正在接收认证

   3. `grant_type`：授权类型，授权码模式默认为 `authorization_code`

   4. `code`：授权码(一次失效), 前一次请求获得的`code`, 这次带上 `code` 去拿到 `token`

   5. `redirect_uri`: 还是回调地址, 这次给你传递的 `token` 以及一些失效信息等数据

      1. ```json
         {    
           "access_token":"ACCESS_TOKEN",
           "token_type":"bearer",
           "expires_in":2592000,
           "refresh_token":"REFRESH_TOKEN",
           "scope":"read",
           "uid":100101
         }
         ```



> 1. 上面的 `client_id` 和 `client_secret` 都需要去qq那边申请, 那边可能把`client_id`叫做 `AppId`等
>
> 2. 获得授权 `code` 和 `token` 这两地址中可能还有其他参数, 比如 `csrf` 哪种校验码等
> 3. 第二步获得 `token` 的过程, 是客户端在后台自动发送的, 对用户不可见





## 第二种方式：隐藏式(简化模式)



有些 Web 应用是纯前端应用，没有后端。这时就不能用上面的方式了，必须将令牌储存在前端。**RFC 6749 就规定了第二种方式，允许直接向前端颁发令牌。这种方式没有授权码这个中间步骤，所以称为（授权码）"隐藏式"（implicit）。**



> 现在程序员搭建博客网站都流行静态网站，例如Hexo、Jekyll等，这类技术栈有一个共同的特点就是没有后端，开发者不需要将精力放在维护后端网站上，只需要专注于内容创作即可。



流程

1. 博客网站上有一个 github 的授权登录按钮, 地址

   1. ```sh
      https://github.com/oauth/authorize?
        response_type=token&
        client_id=CLIENT_ID&
        redirect_uri=CALLBACK_URL&
        scope=read&
        _csrf=111
      ```

   2. 基本上和授权码方式一致, 除了 `response_type=token`, 表示直接从授权服务器直接拿 `Access token`, 少了授权码的过程

2. 用户点击按钮, 跳转到 github, 让用户登录授权, 接着会跳转到 `redirect_uri`的地址, 地址详情大概是这样

   1. ```sh
      https://blog.com/callback#access_token=xxxxxxxxxxxx&token_type=bearer&expires_in=9999&_csrf=xxx
      ```

   2. 令牌的位置是 URL 锚点（fragment），而不是查询字符串（querystring），这是因为 OAuth 2.0 允许跳转网址是 HTTP 协议，因此存在"中间人攻击"的风险，而浏览器跳转时，锚点不会发到服务器，就减少了泄漏令牌的风险。

3. 接下来客户端向资源服务器发送请求，这个请求不需要携带令牌，资源服务器返回一段JS脚本，客户端执行JS脚本，提取出令牌Access Token。



> 这种方式把令牌直接传给前端，是很不安全的。因此，只能用于一些安全要求不高的场景，并且令牌的有效期必须非常短，通常就是会话期间（session）有效，浏览器关掉，令牌就失效了。

## 第三种方式：密码式

**如果你高度信任某个应用，RFC 6749 也允许用户把用户名和密码，直接告诉该应用。该应用就使用你的密码，申请令牌，这种方式称为"密码式"（password）。**



密码模式的流程比较简单:

1. 首先用户在第三方应用的登录页面输入登录凭证（用户名/密码)

   1. ```sh
      https://oauth.qq.com/token?
        grant_type=password&
        username=USERNAME&
        password=PASSWORD&
        client_id=CLIENT_ID
      ```

2. 第三方应用将用户的登录信息发送给授权服务器，获取到令牌Access Token

3. 授权服务器检查用户的登录信息,如果没有问题,授权服务器以JSON的格式发送令牌Access Token给第三方应用

## 第四种方式：凭证式



**最后一种方式是凭证式（client credentials），适用于没有前端的命令行应用，即在命令行下请求令牌。**



流程:

1. 客户端发送一个请求到授权服务器

   1. ```sh
      https://oauth.b.com/token?
        grant_type=client_credentials&
        client_id=CLIENT_ID&
        client_secret=CLIENT_SECRET
      ```

2. 授权服务器验证通过后，会直接返回Access Token给客户端



> 这种方式给出的令牌，是针对客户端使用的，而不是针对用户，即有可能多个用户共享同一个令牌。



# GitHub授权登录



官方文档地址: [Creating an OAuth App - GitHub Docs](https://docs.github.com/en/developers/apps/building-oauth-apps/creating-an-oauth-app)

中文版文档地址: [创建 OAuth 应用程序 - GitHub Docs](https://docs.github.com/cn/developers/apps/building-oauth-apps/creating-an-oauth-app)



![image-20221207111503984](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125311.png)



![image-20221207111727045](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125312.png)



![image-20221207111603938](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125313.png)



然后把上面的 `client_id` 和 `client_secrets` 复制到项目中

![image-20221207111842065](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125315.png)



导入依赖

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-devtools</artifactId>
        <scope>provided</scope>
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
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-client</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.security</groupId>
        <artifactId>spring-security-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```



```java
@RestController
@Slf4j
public class HelloController {
	
	@GetMapping("hello")
	public String hello(Principal principal) {
		return "hello, " + principal.getName();
	}
	
}
```



```yml
spring:
  security:
    user:
      name: zhazha
      password: '{noop}123456'
    oauth2:
      client:
        registration:
          gitee:
            client-name: Gitee
            client-id: b9xxxxxxxxxxxxxxxxxxxxxxx
            client-secret: 61xxxxxxxxxxxxxxxxxxx
            authorization-grant-type: authorization_code
            redirect-uri: '{baseUrl}/login/oauth2/code/{registrationId}'
            scope:
              - user_info
          github:
            client-id: efxxxxxxxxxxxxxxxx
            client-secret: 20xxxxxxxxxxxxxxxxxxxxxxxxxx
        provider:
          gitee:
            authorization-uri: https://gitee.com/oauth/authorize
            token-uri: https://gitee.com/oauth/token
            user-info-uri: https://gitee.com/api/v5/user
            user-name-attribute: name
```



> 这里有很多相关配置:
>
> | `spring.security.oauth2.client.registration.[registrationId]` | `registrationId`                                         |
> | ------------------------------------------------------------ | -------------------------------------------------------- |
> | `spring.security.oauth2.client.registration.[registrationId].client-id` | `clientId`                                               |
> | `spring.security.oauth2.client.registration.[registrationId].client-secret` | `clientSecret`                                           |
> | `spring.security.oauth2.client.registration.[registrationId].client-authentication-method` | `clientAuthenticationMethod`                             |
> | `spring.security.oauth2.client.registration.[registrationId].authorization-grant-type` | `authorizationGrantType`                                 |
> | `spring.security.oauth2.client.registration.[registrationId].redirect-uri` | `redirectUri`                                            |
> | `spring.security.oauth2.client.registration.[registrationId].scope` | `scopes`                                                 |
> | `spring.security.oauth2.client.registration.[registrationId].client-name` | `clientName`                                             |
> | `spring.security.oauth2.client.provider.[providerId].authorization-uri` | `providerDetails.authorizationUri`                       |
> | `spring.security.oauth2.client.provider.[providerId].token-uri` | `providerDetails.tokenUri`                               |
> | `spring.security.oauth2.client.provider.[providerId].jwk-set-uri` | `providerDetails.jwkSetUri`                              |
> | `spring.security.oauth2.client.provider.[providerId].issuer-uri` | `providerDetails.issuerUri`                              |
> | `spring.security.oauth2.client.provider.[providerId].user-info-uri` | `providerDetails.userInfoEndpoint.uri`                   |
> | `spring.security.oauth2.client.provider.[providerId].user-info-authentication-method` | `providerDetails.userInfoEndpoint.authenticationMethod`  |
> | `spring.security.oauth2.client.provider.[providerId].user-name-attribute` | `providerDetails.userInfoEndpoint.userNameAttributeName` |



> 为什么上面可以直接使用 `github` 呢? 因为他有默认配置`CommonOAuth2Provider`, 配置了`GOOGLE`, `GITHUB`, `FACEBOOK`和`OKTA`
>
> ```java
> GITHUB {
> 
>    @Override
>    public Builder getBuilder(String registrationId) {
>       ClientRegistration.Builder builder = getBuilder(registrationId,
>             ClientAuthenticationMethod.CLIENT_SECRET_BASIC, DEFAULT_REDIRECT_URL);
>       builder.scope("read:user");
>       builder.authorizationUri("https://github.com/login/oauth/authorize");
>       builder.tokenUri("https://github.com/login/oauth/access_token");
>       builder.userInfoUri("https://api.github.com/user");
>       builder.userNameAttributeName("id");
>       builder.clientName("GitHub");
>       return builder;
>    }
> ```





直接访问 `/hello` 会重定向到 `github` 地址:

```sh
https://github.com/login/oauth/authorize?response_type=code&client_id=efyyyyyyyyyyyyy&scope=read:user&state=EdJGfXS5W7j6waCQSXzkfxEcrlLdRbJyE8fMe3U2utU%3D&redirect_uri=http://localhost:8080/login/oauth2/code/github
```



![image-20221207114213904](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125316.png)



> 踩坑: 如果你设置了 FastGit 之类的工具, 可能导致 Github SSL 报错, 在认证的时候需要关闭改功能



在这里加上 Gitee 网站上的配置吧



![image-20221208214353037](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125317.png)

从这个地方入手, 配置好

![image-20221208214439247](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125318.png)



![image-20221208214458877](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125319.png)



## 底层都做了什么?



首先回忆下OAuth2认证的过程, 大体上有两个重要步骤

1. 获得 `code` 的过程
2. 借助 `code` 获得 `access_token` 相关对象的过程



![image-20221209011427525](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125320.png)

在第一个过程中, 客户端发送了三个参数, 然后授权服务器验证成功借助客户端发送的redirect_uri携带 code 参数返回给客户端



![image-20221209012226362](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090125321.png)



第二步将上面几个参数一起传递给授权服务器, 其中`client-secret`参数和`client-id`参数需要事先去授权服务器创建第三方APP



> 一般这个请求由客户端内部自主请求, 用户不会在浏览器看到请求 `access_token` 的过程



### `OAuth2ClientAutoConfiguration`



```java
@AutoConfiguration(before = SecurityAutoConfiguration.class)
@ConditionalOnClass({ EnableWebSecurity.class, ClientRegistration.class })
@ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.SERVLET)
@Import({ OAuth2ClientRegistrationRepositoryConfiguration.class, OAuth2WebSecurityConfiguration.class })
public class OAuth2ClientAutoConfiguration {

}
```



代码从这里开始

1. `@AutoConfiguration(before = SecurityAutoConfiguration.class)`

   表示`OAuth2ClientAutoConfiguration`自动配置类的加载优先于`SecurityAutoConfiguration`

2. `@ConditionalOnClass({ EnableWebSecurity.class, ClientRegistration.class })`保证`classpath`中导入了spring security依赖和spring oauth认证依赖包

3. `@ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.SERVLET)`保证是servlet项目

4. 导入两个配置类`OAuth2ClientRegistrationRepositoryConfiguration`和`OAuth2WebSecurityConfiguration`



> 下面我们就不分析这么细了

### `OAuth2ClientRegistrationRepositoryConfiguration`和`OAuth2WebSecurityConfiguration`



现在我们分析这两个类



#### `OAuth2ClientRegistrationRepositoryConfiguration`

```java
@Configuration(proxyBeanMethods = false)
@EnableConfigurationProperties(OAuth2ClientProperties.class)
@Conditional(ClientsConfiguredCondition.class)
class OAuth2ClientRegistrationRepositoryConfiguration {

   @Bean
   @ConditionalOnMissingBean(ClientRegistrationRepository.class)
   InMemoryClientRegistrationRepository clientRegistrationRepository(OAuth2ClientProperties properties) {
      List<ClientRegistration> registrations = new ArrayList<>(
            OAuth2ClientPropertiesRegistrationAdapter.getClientRegistrations(properties).values());
      return new InMemoryClientRegistrationRepository(registrations);
   }

}
```



1. `@Conditional(ClientsConfiguredCondition.class)`满足条件才能加载, 这里的条件主要还是判断能不能拿到`registrations`变量
2. `InMemoryClientRegistrationRepository`主要提供了针对`ClientRegistration`对象的增查功能
   1. ![image-20221209002222618](https://jsd.cdn.zzko.cn/gh/b/blog_images@main/blog/202212090022708.png)
   2. 注意看接口, 等下会有跟这个接口相关的功能
   3. `ClientRegistration`对象主要保存了认证信息的一些属性, 比如 `client_id`, `redirect_url`等
   4. 这些数据都被保存在内存中, 说白了, 就是`InMemoryClientRegistrationRepository`的一个`Map`属性



> 核心类: `ClientRegistrationRepository`
>
> 这里相当于在OAuth认证过程中开始组装参数的过程, 还没发出第一次获取授权`code`请求的时候

#### `OAuth2WebSecurityConfiguration`



```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnBean(ClientRegistrationRepository.class)
class OAuth2WebSecurityConfiguration {

   @Bean
   @ConditionalOnMissingBean
   OAuth2AuthorizedClientService authorizedClientService(ClientRegistrationRepository clientRegistrationRepository) {
      return new InMemoryOAuth2AuthorizedClientService(clientRegistrationRepository);
   }

   @Bean
   @ConditionalOnMissingBean
   OAuth2AuthorizedClientRepository authorizedClientRepository(OAuth2AuthorizedClientService authorizedClientService) {
      return new AuthenticatedPrincipalOAuth2AuthorizedClientRepository(authorizedClientService);
   }

   @Configuration(proxyBeanMethods = false)
   @ConditionalOnDefaultWebSecurity
   static class OAuth2SecurityFilterChainConfiguration {

      @Bean
      SecurityFilterChain oauth2SecurityFilterChain(HttpSecurity http) throws Exception {
         http.authorizeRequests((requests) -> requests.anyRequest().authenticated());
         http.oauth2Login(Customizer.withDefaults());
         http.oauth2Client();
         return http.build();
      }

   }

}
```



1. `@ConditionalOnBean(ClientRegistrationRepository.class)`, 条件判断, 这里将会和上头的`InMemoryClientRegistrationRepository`对象联动, 改对象的接口就是`ClientRegistrationRepository`, 主要的目的是提供了找到`ClientRegistration`的功能

2. ```java
   @Bean
   @ConditionalOnMissingBean
   OAuth2AuthorizedClientService authorizedClientService(ClientRegistrationRepository clientRegistrationRepository) {
       return new InMemoryOAuth2AuthorizedClientService(clientRegistrationRepository);
   }
   ```

   1. `OAuth2AuthorizedClientService`对象提供了针对`OAuth2AuthorizedClient`的增删查功能

   2. `OAuth2AuthorizedClient`对象主要保存了认证成功的`Client`对象

      1. 这个`OAuth2AuthorizedClient`对象保存了

         1. `ClientRegistration`(前面刚说的)

         2. `principalName`(用户名)

         3. `accessToken: OAuth2AccessToken`认证成功的`access_token`对象(这个对象保存了scope, token类型, 过期时间, 创建时间)

         4. `refreshToken: OAuth2RefreshToken`刷新`access_token`值的对象, `access_token`是有过期时间的, 如果认证官方提供了刷新 `access_token` 的功能, 就需要借助`refreshToken`去更新过期的`access_token`

            > `access_token`存在安全问题, 不能长时间存在, 所以我们需要在每次访问请求时判断 `access_token`是否过期, 以即时更新

   3. `InMemoryOAuth2AuthorizedClientService`这个对象是`OAuth2AuthorizedClientService`实现类, 将对象保存在属性中

      1. `authorizedClients: Map<OAuth2AuthorizedClientId, OAuth2AuthorizedClient>`这里面面有两个不熟悉的存放数据的结构
         1. `OAuth2AuthorizedClientId`: 里面保存了`clientRegistrationId`和`principalName`用户名
         2. `OAuth2AuthorizedClient`上面已经研究过了
         3. `InMemoryOAuth2AuthorizedClientService`对象的增删查跟`authorizedClients`对象有关系
      2. `clientRegistrationRepository: ClientRegistrationRepository`这个对象主要负责获取`ClientRegistration`对象, 在`InMemoryOAuth2AuthorizedClientService`这个类中只有读取`ClientRegistration`判断是否为空的功能, 而且是在加载和删除两个函数中



```java
@Bean
@ConditionalOnMissingBean
OAuth2AuthorizedClientRepository authorizedClientRepository(OAuth2AuthorizedClientService authorizedClientService) {
   return new AuthenticatedPrincipalOAuth2AuthorizedClientRepository(authorizedClientService);
}
```

1. 接口`OAuth2AuthorizedClientRepository`提供了三个功能: 加载, 保存和删除认证后对象`OAuth2AuthorizedClient`
2. spring security默认使用该接口的实现类: `AuthenticatedPrincipalOAuth2AuthorizedClientRepository`, 这里有三个属性`authenticationTrustResolver`, `authorizedClientService`和`anonymousAuthorizedClientRepository`
   1. `authenticationTrustResolver`属性主要判断是`memberMe`还是`anonymous`
   2. `authorizedClientService`操作的是在内存中的`OAuth2AuthorizedClient`对象, 这个属性在构建Bean的时候已经保存进来了
   3. `anonymousAuthorizedClientRepository`属性操作的是`Session`中的`OAuth2AuthorizedClient`



```java
@Configuration(proxyBeanMethods = false)
@ConditionalOnDefaultWebSecurity
static class OAuth2SecurityFilterChainConfiguration {

   @Bean
   SecurityFilterChain oauth2SecurityFilterChain(HttpSecurity http) throws Exception {
      http.authorizeRequests((requests) -> requests.anyRequest().authenticated());
      http.oauth2Login(Customizer.withDefaults());
      http.oauth2Client();
      return http.build();
   }

}
```



1. `@ConditionalOnDefaultWebSecurity`如果没有自己web security配置类的话, 下面的配置类才会生效



接下来就是核心代码的分析了, 等下, 总结下上面的整个过程



1. 首先是`ClientRegistrationRepository`, 主要是读取我们配置的`ClientRegistration`
2. 然后是`OAuth2AuthorizedClientService`, 主要修改在内存中的`OAuth2AuthorizedClient`认证后信息保存对象
3. `OAuth2AuthorizedClientRepository`, 修改在`session`中的`OAuth2AuthorizedClient`对象
4. 最后是`SecurityFilterChain`, 懂得都懂



所以最终就围绕着两个对象, 一个是`ClientRegistration`, 另一个是`OAuth2AuthorizedClient`

还有`OAuth2AuthorizedClient`对象明摆着可以自己继承扩展它

![image-20221209173154519](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221209173154519.png)



### 核心代码分析



> 这次的核心代码不使用流程图分析了



#### `oauth2Login`



```java
@Bean
SecurityFilterChain oauth2SecurityFilterChain(HttpSecurity http) throws Exception {
   http.authorizeRequests((requests) -> requests.anyRequest().authenticated());
   http.oauth2Login(Customizer.withDefaults());
   http.oauth2Client();
   return http.build();
}
```



`OAuth2LoginConfigurer`的方法`init`:



在这个方法中, 我们能够看到`OAuth2LoginAuthenticationFilter`这个过滤器被创建



![image-20221209193005864](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221209193005864.png)



1. 该`OAuth2LoginAuthenticationFilter`里面被设置了两个仓库类, 也就是我们前面强调的两个被操作对象: `ClientRegistration`和`OAuth2AuthorizedClient`, 还有一个是该过滤器将要处理的 `url` 地址`/login/oauth2/code/*`, 并且创建了个`url`的匹配器

> `OAuth2LoginAuthenticationFilter`这个过滤器比较重要



2. 配置了认证错误后访问的地址: `/login?error`
3. 初始化登出功能
4. 判断是否已经配置了`permitAll`, 让, 登录页面地址, 登陆地址和错误地址加入到白名单中, 允许访问, 这里`permitAll = false`
5. 配置默认授权入口点, 该入口点主要功能在https和http之间切换
6. 还创建了`OAuth2LoginAuthenticationProvider`提供认证使用
7. 最后配置`DefaultLoginPageGeneratingFilter`对象, 启动 oauth认证, 添加认证地址, 登录和失败地址



#### `oauth2Client`



核心类:

```java
OAuth2AuthorizationCodeAuthenticationProvider
OAuth2AuthorizationRequestRedirectFilter
OAuth2AuthorizationCodeGrantFilter
```





现在我们开始跟流程分析

#### 从我们的网站跳转到`gitee`的过程

首先打开登录首页后, 点击`Gitee`按钮, 访问`/oauth2/authorization/gitee`地址准备跳转到`gitee`

1. `OAuth2AuthorizationRequestRedirectFilter`拦截下来的

   1. > 第一波跳转主要是为了从我们的网站跳转到 授权网站的地址, 准备拿到 `code`授权码

2. 首先进入的是`doFilterInternal`函数

3. `resolve`函数解析得到`OAuth2AuthorizationRequest`对象

   1. 这里明显可以看出用于存放前端解析出来的数据

4. 调用`return resolve(request, "gitee", "login")`

5. `this.clientRegistrationRepository.findByRegistrationId("gitee")`获取`ClientRegistration`对象

   1. 调用的是这个对象`InMemoryClientRegistrationRepository`也就是从内存中读取数据

   2. ```json
      {
           "registrationId": "gitee",
           "clientId": "b9xxxxxxxxxxxxxxxxxxxxxxx",
           "clientSecret": "61xxxxxxxxxxxxxxxxxxxxxx",
           "clientAuthenticationMethod": {
                "value": "client_secret_basic"
           },
           "authorizationGrantType": {
                "value": "authorization_code"
           },
           "redirectUri": "{baseUrl}/login/oauth2/code/{registrationId}",
           "scopes": [
                "user_info"
           ],
           "providerDetails": {
                "authorizationUri": "https://gitee.com/oauth/authorize",
                "tokenUri": "https://gitee.com/oauth/token",
                "userInfoEndpoint": {
                     "uri": "https://gitee.com/api/v5/user",
                     "authenticationMethod": {
                          "value": "header"
                     },
                     "userNameAttributeName": "name"
                },
                "configurationMetadata": {}
           },
           "clientName": "Gitee"
      }
      ```

6. 将上面的对象传递给 `getBuilder`函数

   1. 判断是不是`AuthorizationGrantType.AUTHORIZATION_CODE`类型, 是

   2. 获得`OAuth2AuthorizationRequest.authorizationCode()`然后给attribute, key = "registration_id", value 等于`gitee`

   3. 判断 `scope` 是否为空, 这里不为空, 我配置了 `user_info`, 但是它还有判断OpenID, 这里我们没有启动

      1. ```java
         if (!CollectionUtils.isEmpty(clientRegistration.getScopes())
               && clientRegistration.getScopes().contains(OidcScopes.OPENID))
         ```

   4. 直接返回`OAuth2AuthorizationRequest.Builder builder`

7. `String redirectUriStr = expandRedirectUri(request, clientRegistration, "login")`

   1. 这个方法开头直接创建一个Map集合`uriVariables`

   2. 拿到`http://localhost:8080/oauth2/authorization/gitee`, 并且创建一个`UriComponents`对象

   3. ![image-20221210024138069](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210024138069.png)

   4. 最终这个变量内容大致是这样:

      1. ```json
         {
              "basePort": ":8080",
              "baseUrl": "http://localhost:8080",
              "basePath": "",
              "baseHost": "localhost",
              "registrationId": "gitee",
              "baseScheme": "http",
              "action": "login"
         }
         ```

      2. `clientRegistration.getRedirectUri()`拿到`{baseUrl}/login/oauth2/code/{registrationId}`

   5. 最终返回这个字符串`http://localhost:8080/login/oauth2/code/gitee`

8. 接着就是`OAuth2AuthorizationRequest.Builder.builder`的过程了,这个过程创建了`OAuth2AuthorizationRequest`对象, 在这个`build`中构建了一个对象

   1. ```json
      {
           "authorizationUri": "https://gitee.com/oauth/authorize",
           "responseType": {
                "value": "code"
           },
           "clientId": "b9xxxxxxxxxxxxxxxxx",
           "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
           "scopes": [
                "user_info"
           ],
           "state": "jBAXBNes_M6Oj-SsunPf4UVYEXXNWCPM0hGlZSa7594=",
           "additionalParameters": {},
           "authorizationRequestUri": "https://gitee.com/oauth/authorize?response_type=code&client_id=b9xxxxxxxxxxxxxxxxxxxx&scope=user_info&state=jBAXBNes_M6Oj-SsunPf4UVYEXXNWCPM0hGlZSa7594%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee",
           "attributes": {
                "registration_id": "gitee"
           }
      }
      ```

   2. 涉及到的类![image-20221210030219379](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210030219379.png)

9. 现在在`OAuth2AuthorizationRequestRedirectFilter#doFilterInternal`函数调用`sendRedirectForAuthorization`函数

10. ```java
    sendRedirectForAuthorization(HttpServletRequest request, HttpServletResponse response,
          OAuth2AuthorizationRequest authorizationRequest)
    ```

    1. 继续判断是不是`code`授权码方式, 是

    2. `this.authorizationRequestRepository.saveAuthorizationRequest(authorizationRequest, request, response);`

    3. 跳转到这个类`HttpSessionOAuth2AuthorizationRequestRepository`

    4. 拿到`state`, 但因为不是多`OAuth2AuthorizationRequest`所以没有执行, 否则存储到`session`中的数据是`Map<String, OAuth2AuthorizationRequest>`对象, 将 `state`作为`key`, 那个`Map`作为`value`存储`authorizationRequests.put(state, authorizationRequest);`

    5. `request.getSession().setAttribute(this.sessionAttributeName, authorizationRequest);`,  `key = "org.springframework.security.oauth2.client.web.HttpSessionOAuth2AuthorizationRequestRepository.AUTHORIZATION_REQUEST", value = "authorizationRequest"` 对象存储到`Session`中, 上面的

    6. `authorizationRequest`对象的`JSON`是

       1. ```json
          {
               "authorizationUri": "https://gitee.com/oauth/authorize",
               "responseType": {
                    "value": "code"
               },
               "clientId": "b9aaaaaaaaaaaaaaaaaaa",
               "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
               "scopes": [
                    "user_info"
               ],
               "state": "jBAXBNes_M6Oj-SsunPf4UVYEXXNWCPM0hGlZSa7594=",
               "additionalParameters": {},
               "authorizationRequestUri": "https://gitee.com/oauth/authorize?response_type=code&client_id=b9aaaaaaaaaaaaaaaa&scope=user_info&state=jBAXBNes_M6Oj-SsunPf4UVYEXXNWCPM0hGlZSa7594%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee",
               "attributes": {
                    "registration_id": "gitee"
               }
          }
          ```

    7. `DefaultRedirectStrategy#sendRedirect(req, res, "https://gitee.com/oauth/authorize?response_type=code&client_id=b9aaaaaaaaaaaaaaaaaa&scope=user_info&state=jBAXBNes_M6Oj-SsunPf4UVYEXXNWCPM0hGlZSa7594%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee")`

    8. `redirectUrl = response.encodeRedirectURL(redirectUrl)`解码上面的地址

    9. 重定向到上面的解码出来的`url`

       1. ```sh
          https://gitee.com/oauth/authorize?response_type=code&client_id=b9aaaaa&scope=user_info&state=jBAXBNes_M6Oj-SsunPf4UVYEXXNWCPM0hGlZSa7594%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee
          ```



#### `gitee`账户密码登录成功跳转回来的过程



- 紧接着是`OAuth2LoginAuthenticationFilter#attemptAuthentication`过滤器

- ![image-20221210032226672](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210032226672.png)

- ```java
  // 是否认证, 认证的话直接跳过, 否则抛出异常
  if (!OAuth2AuthorizationResponseUtils.isAuthorizationResponse(params)) {
     OAuth2Error oauth2Error = new OAuth2Error(OAuth2ErrorCodes.INVALID_REQUEST);
     throw new OAuth2AuthenticationException(oauth2Error, oauth2Error.toString());
  }
  ```

- `HttpSessionOAuth2AuthorizationRequestRepository`中删除`OAuth2AuthorizationRequest`对象

- ```java
  @Override
  public OAuth2AuthorizationRequest removeAuthorizationRequest(HttpServletRequest request) {
      // 拿到 state 的值
      String stateParameter = this.getStateParameter(request);
      if (stateParameter == null) {
          return null;
      }
      // new HashMap 本来是需要从 session 中拿的
      Map<String, OAuth2AuthorizationRequest> authorizationRequests = this.getAuthorizationRequests(request);
      OAuth2AuthorizationRequest originalRequest = authorizationRequests.remove(stateParameter);
      if (authorizationRequests.size() == 0) {
          // 从 session中删除 org.springframework.security.oauth2.client.web.HttpSessionOAuth2AuthorizationRequestRepository.AUTHORIZATION_REQUEST
          request.getSession().removeAttribute(this.sessionAttributeName);
      }
      else if (authorizationRequests.size() == 1) {
          request.getSession().setAttribute(this.sessionAttributeName,
                                            authorizationRequests.values().iterator().next());
      }
      else {
          request.getSession().setAttribute(this.sessionAttributeName, authorizationRequests);
      }
      return originalRequest;
  }
  ```



`OAuth2LoginAuthenticationFilter`



```java
@Override
public Authentication attemptAuthentication(HttpServletRequest request, HttpServletResponse response)
      throws AuthenticationException {
   // 前面这几行代码分析过了, 就拿到了 code 和 state, 这两个参数需要从gitee那边返回过来
   // 这里拿到了 OAuth2AuthorizationRequest
    // 这里拿到了认证的请求
   OAuth2AuthorizationRequest authorizationRequest = this.authorizationRequestRepository
         .removeAuthorizationRequest(request, response);
   if (authorizationRequest == null) {
      OAuth2Error oauth2Error = new OAuth2Error(AUTHORIZATION_REQUEST_NOT_FOUND_ERROR_CODE);
      throw new OAuth2AuthenticationException(oauth2Error, oauth2Error.toString());
   }
    // 这里拿到认证的类型也就是registrationId, 这里类似于 id , 值是 gitee
   String registrationId = authorizationRequest.getAttribute(OAuth2ParameterNames.REGISTRATION_ID);
    // 从仓库中拿到 ClientRegistration 对象
    // 这里两个值的区别可以看图一
    // 说白了就是拿到我们在 application.yml配置的数据, 或者在OAuth2ClientRegistrationRepositoryConfiguration这列默认配置的ClientRegistrationRepository Bean对象, 而这个Bean对象默认也是读取的我们application.yml中配置的数据 @ConfigurationProperties(prefix = "spring.security.oauth2.client")
    // 那么拿到 application.yml 配置的目的是什么? 简单, 拿到 clientId 和 clientSecret等这些用于后续获取 token 的凭证
   ClientRegistration clientRegistration = this.clientRegistrationRepository.findByRegistrationId(registrationId);
   if (clientRegistration == null) {
      OAuth2Error oauth2Error = new OAuth2Error(CLIENT_REGISTRATION_NOT_FOUND_ERROR_CODE,
            "Client Registration not found with Id: " + registrationId, null);
      throw new OAuth2AuthenticationException(oauth2Error, oauth2Error.toString());
   }
   // @formatter:off
    // http://localhost:8080/login/oauth2/code/gitee?code=b2c3e1ad96f15e5637dfec4fea0083cd3dc030ce4121bdcadc018dd92010be4c&state=96qngadtGyUrAUx_UONNl4iOL0uSRI5pnC0nY-Jd8b4%3D
    // 从上面的字符串中获取 http://localhost:8080/login/oauth2/code/gitee 路径
   String redirectUri = UriComponentsBuilder.fromHttpUrl(UrlUtils.buildFullRequestUrl(request))
         .replaceQuery(null)
         .build()
         .toUriString();
   // @formatter:on
    // 在这里获得了认证的响应信息, 可以看 json一
    // 这个对象有重定向地址: http://localhost:8080/login/oauth2/code/gitee
    // state: 类似csrf, 防止跨站session攻击
    // code: 我们需要的核心 code, 第一次请求 gitee 所获得的授权码
   OAuth2AuthorizationResponse authorizationResponse = OAuth2AuthorizationResponseUtils.convert(params,
         redirectUri);
    // 这行代码最终获得 WebAuthenticationDetails
    // 很熟悉的一个类, 在我们图片认证的时候, 学习过这个类
    // 主要的目的是存放额外信息, 我们也可以将我们的 token 从 request 中拿出来存放到这里
   Object authenticationDetails = this.authenticationDetailsSource.buildDetails(request);
    // 看json2 
    // 其他东西都懂, 需要关注一点: authenticated: false
   OAuth2LoginAuthenticationToken authenticationRequest = new OAuth2LoginAuthenticationToken(clientRegistration,
         new OAuth2AuthorizationExchange(authorizationRequest, authorizationResponse));
    // 保存额外信息, 如果你有自定义该对象添加 token 属性的话, 需要继承两个类
    // 一个是: WebAuthenticationDetailsSource
    // 另一个是: WebAuthenticationDetails
    // 第三步: http.oauth2Login().authenticationDetailsSource(你自定义的WebAuthenticationDetailsSource对象);
   authenticationRequest.setDetails(authenticationDetails);
    // 认证代码, 走的是 OAuth2LoginAuthenticationProvider 的 authenticate 函数
    // 现在我们拿着 clientId clientSecret 和 code 去认证
    // 详情看 下面 代码1
   OAuth2LoginAuthenticationToken authenticationResult = (OAuth2LoginAuthenticationToken) this
         .getAuthenticationManager().authenticate(authenticationRequest);
   OAuth2AuthenticationToken oauth2Authentication = this.authenticationResultConverter
         .convert(authenticationResult);
   Assert.notNull(oauth2Authentication, "authentication result cannot be null");
   oauth2Authentication.setDetails(authenticationDetails);
   OAuth2AuthorizedClient authorizedClient = new OAuth2AuthorizedClient(
         authenticationResult.getClientRegistration(), oauth2Authentication.getName(),
         authenticationResult.getAccessToken(), authenticationResult.getRefreshToken());
   // 使用InMemoryOAuth2AuthorizedClientService保存 图二 的对象 
   this.authorizedClientRepository.saveAuthorizedClient(authorizedClient, oauth2Authentication, request, response);
   return oauth2Authentication;
}
```



那么拿到的这个`oauth2Authentication`对象又在哪里保存呢?

![image-20221211002959386](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221211002959386.png)



`this.securityContextRepository.saveContext(context, request, response)`这行代码的接口是这个:

`SecurityContextRepository`, 意味着我们可以实现该接口对`SecurityContext`进行增删改查





图一:

![image-20221210160244517](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210160244517.png)



图二:

![image-20221211002342262](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221211002342262.png)



json1:

```json
{
     "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
     "state": "96qngadtGyUrAUx_UONNl4iOL0uSRI5pnC0nY-Jd8b4=",
     "code": "b2xxxx"
}
```



json2:

```json
{
     "clientRegistration": {
          "registrationId": "gitee",
          "clientId": "b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a",
          "clientSecret": "6176e926f9ce31d1008e8339b6d3fad1849bf3f8124c692355ec6e07efa25241",
          "clientAuthenticationMethod": {
               "value": "client_secret_basic"
          },
          "authorizationGrantType": {
               "value": "authorization_code"
          },
          "redirectUri": "{baseUrl}/login/oauth2/code/{registrationId}",
          "scopes": [
               "user_info"
          ],
          "providerDetails": {
               "authorizationUri": "https://gitee.com/oauth/authorize",
               "tokenUri": "https://gitee.com/oauth/token",
               "userInfoEndpoint": {
                    "uri": "https://gitee.com/api/v5/user",
                    "authenticationMethod": {
                         "value": "header"
                    },
                    "userNameAttributeName": "name"
               },
               "configurationMetadata": {}
          },
          "clientName": "Gitee"
     },
     "authorizationExchange": {
          "authorizationRequest": {
               "authorizationUri": "https://gitee.com/oauth/authorize",
               "responseType": {
                    "value": "code"
               },
               "clientId": "b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a",
               "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
               "scopes": [
                    "user_info"
               ],
               "state": "96qngadtGyUrAUx_UONNl4iOL0uSRI5pnC0nY-Jd8b4=",
               "additionalParameters": {},
               "authorizationRequestUri": "https://gitee.com/oauth/authorize?response_type=code&client_id=b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a&scope=user_info&state=96qngadtGyUrAUx_UONNl4iOL0uSRI5pnC0nY-Jd8b4%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee",
               "attributes": {
                    "registration_id": "gitee"
               }
          },
          "authorizationResponse": {
               "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
               "state": "96qngadtGyUrAUx_UONNl4iOL0uSRI5pnC0nY-Jd8b4=",
               "code": "b2c3e1ad96f15e5637dfec4fea0083cd3dc030ce4121bdcadc018dd92010be4c"
          }
     },
     "authorities": [],
     "authenticated": false
}
```



代码1:

`OAuth2LoginAuthenticationProvider#authenticate`



```java
@Override
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
    // 看下面对象详解
   OAuth2LoginAuthenticationToken loginAuthenticationToken = (OAuth2LoginAuthenticationToken) authentication;
   // 
   if (loginAuthenticationToken.getAuthorizationExchange().getAuthorizationRequest().getScopes()
         .contains("openid")) {
      // This is an OpenID Connect Authentication Request so return null
      // and let OidcAuthorizationCodeAuthenticationProvider handle it instead
      return null;
   }
   OAuth2AuthorizationCodeAuthenticationToken authorizationCodeAuthenticationToken;
   try {
// 这里进行OAuth2AuthorizationCodeAuthenticationProvider#authenticate
       // 认证器的认证过程, 详细代码看下面 代码2
      authorizationCodeAuthenticationToken = (OAuth2AuthorizationCodeAuthenticationToken) this.authorizationCodeAuthenticationProvider
            .authenticate(new OAuth2AuthorizationCodeAuthenticationToken(
                  loginAuthenticationToken.getClientRegistration(),
                  loginAuthenticationToken.getAuthorizationExchange()));
   }
   catch (OAuth2AuthorizationException ex) {
      OAuth2Error oauth2Error = ex.getError();
      throw new OAuth2AuthenticationException(oauth2Error, oauth2Error.toString(), ex);
   }
   OAuth2AccessToken accessToken = authorizationCodeAuthenticationToken.getAccessToken();
    // 拿到扩展参数
   Map<String, Object> additionalParameters = authorizationCodeAuthenticationToken.getAdditionalParameters();
    // 获得用户详细信息, 通过https://gitee.com/api/v5/user方法获得, 这个方法的最终目的是
    // 创建 DefaultOAuth2User 对象, 该对象用于存放一些认证后的数据, 比如认证后的authority对象信息, 可以根据authority查找json格式
   OAuth2User oauth2User = this.userService.loadUser(new OAuth2UserRequest(
         loginAuthenticationToken.getClientRegistration(), accessToken, additionalParameters));
   Collection<? extends GrantedAuthority> mappedAuthorities = this.authoritiesMapper
         .mapAuthorities(oauth2User.getAuthorities());
   OAuth2LoginAuthenticationToken authenticationResult = new OAuth2LoginAuthenticationToken(
         loginAuthenticationToken.getClientRegistration(), loginAuthenticationToken.getAuthorizationExchange(),
         oauth2User, mappedAuthorities, accessToken, authorizationCodeAuthenticationToken.getRefreshToken());
   authenticationResult.setDetails(loginAuthenticationToken.getDetails());
    // 最终返回了一个完整的结果 OAuth2LoginAuthenticationToken对象, 可以搜索OAuth2LoginAuthenticationToken查看json
    // 回到 OAuth2LoginAuthenticationFilter 类继续分析源码
   return authenticationResult;
}
```



`OAuth2LoginAuthenticationToken`对象详解 



```java
private OAuth2User principal;

private ClientRegistration clientRegistration;

private OAuth2AuthorizationExchange authorizationExchange;
// 存放 token 的地方, 其中还包括 过期时间等
private OAuth2AccessToken accessToken;
// 存放 刷新 token 的 refreshToken, 主要在 token即将过期时刷新 token
private OAuth2RefreshToken refreshToken;
```



代码2:

`OAuth2AuthorizationCodeAuthenticationProvider#authenticate`



```java
@Override
public Authentication authenticate(Authentication authentication) throws AuthenticationException {
   OAuth2AuthorizationCodeAuthenticationToken authorizationCodeAuthentication = (OAuth2AuthorizationCodeAuthenticationToken) authentication;
    // 可以看 json3
    // redirectUri: 认证成功跳转地址
    // state: csrf
    // code: 授权码
   OAuth2AuthorizationResponse authorizationResponse = authorizationCodeAuthentication.getAuthorizationExchange()
         .getAuthorizationResponse();
   if (authorizationResponse.statusError()) {
      throw new OAuth2AuthorizationException(authorizationResponse.getError());
   }
   OAuth2AuthorizationRequest authorizationRequest = authorizationCodeAuthentication.getAuthorizationExchange()
         .getAuthorizationRequest();
    // 两个 state 是否不相同?
   if (!authorizationResponse.getState().equals(authorizationRequest.getState())) {
       // 意味着 state 不同, 所以认证失败
      OAuth2Error oauth2Error = new OAuth2Error(INVALID_STATE_PARAMETER_ERROR_CODE);
      throw new OAuth2AuthorizationException(oauth2Error);
   }
    // 在这里能够拿到 access_token
    // 可以看下面该函数的代码, 就不给标签了, 直接搜索getTokenResponse方法就行了
   OAuth2AccessTokenResponse accessTokenResponse = this.accessTokenResponseClient.getTokenResponse(
         new OAuth2AuthorizationCodeGrantRequest(authorizationCodeAuthentication.getClientRegistration(),
               authorizationCodeAuthentication.getAuthorizationExchange()));
    // 最终创建了一个OAuth2AuthorizationCodeAuthenticationToken对象, 详细json在下面
   OAuth2AuthorizationCodeAuthenticationToken authenticationResult = new OAuth2AuthorizationCodeAuthenticationToken(
         authorizationCodeAuthentication.getClientRegistration(),
         authorizationCodeAuthentication.getAuthorizationExchange(), accessTokenResponse.getAccessToken(),
         accessTokenResponse.getRefreshToken(), accessTokenResponse.getAdditionalParameters());
   authenticationResult.setDetails(authorizationCodeAuthentication.getDetails());
   return authenticationResult;
}
```



json3:

```json
{
     "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
     "state": "jbwPYnA2_5YSHgqzqR8vPYlnu4kAWKvyH0oJ0sEoj6k=",
     "code": "da6924d9f6258508嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻嘻"
}
```



```java
@Override
public OAuth2AccessTokenResponse getTokenResponse(
      OAuth2AuthorizationCodeGrantRequest authorizationCodeGrantRequest) {
    // 这个RequestEntity的json在下面
   RequestEntity<?> request = this.requestEntityConverter.convert(authorizationCodeGrantRequest);
   ResponseEntity<OAuth2AccessTokenResponse> response = getResponse(request);
   OAuth2AccessTokenResponse tokenResponse = response.getBody();
   if (CollectionUtils.isEmpty(tokenResponse.getAccessToken().getScopes())) {
      tokenResponse = OAuth2AccessTokenResponse.withResponse(tokenResponse).scopes(authorizationCodeGrantRequest.getClientRegistration().getScopes())
            .build();
   }
   return tokenResponse;
}

private ResponseEntity<OAuth2AccessTokenResponse> getResponse(RequestEntity<?> request) {
    try {
        // RestTemplate 请求网址, 并返回 access_token 
        return this.restOperations.exchange(request, OAuth2AccessTokenResponse.class);
    }
    catch (RestClientException ex) {
        OAuth2Error oauth2Error = new OAuth2Error(INVALID_TOKEN_RESPONSE_ERROR_CODE,
                                                  "An error occurred while attempting to retrieve the OAuth 2.0 Access Token Response: "
                                                  + ex.getMessage(),
                                                  null);
        throw new OAuth2AuthorizationException(oauth2Error, ex);
    }
}
```



`RequestEntity`:

```json
{
     "method": "POST",
     "url": "https://gitee.com/oauth/token",
     "type": "class org.springframework.util.LinkedMultiValueMap",
     "headers": {
          "Accept": [
               "application/json;charset=UTF-8"
          ],
          "Content-Type": [
               "application/x-www-form-urlencoded;charset=UTF-8"
          ],
          "Authorization": [
               "Basic Yjk5YzNiODE0MzE3NjRliNmQzZmFkMTg0OWJmM2Y4MTI0YzY5MjM1NWVjNmUwN2VmYTI1MjQx"
          ]
     },
     "body": {
          "grant_type": [
               "authorization_code"
          ],
          "code": [
               "f1a5xxxxxxxxxxxxxxxxxxxxxxxxx6"
          ],
          "redirect_uri": [
               "http://localhost:8080/login/oauth2/code/gitee"
          ]
     }
}
```



![RestTemplate的代码](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210220415550.png)



![image-20221210221943523](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210221943523.png)



`response`读取出来的值在上面的`OAuth2AccessTokenResponseHttpMessageConverter`中读取出Map的类型

紧接着在`DefaultMapOAuth2AccessTokenResponseConverter`将`Map`转化成`OAuth2AccessTokenResponse`

![image-20221210222513471](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210222513471.png)



中间那个循环是读取额外的数据

```java
for (Map.Entry<String, Object> entry : source.entrySet()) {
   if (!TOKEN_RESPONSE_PARAMETER_NAMES.contains(entry.getKey())) {
      additionalParameters.put(entry.getKey(), entry.getValue());
   }
}
```



![image-20221210222650340](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210222650340.png)



最终构建一个`OAuth2AccessTokenResponse`对象

```java
return OAuth2AccessTokenResponse.withToken(accessToken)
      .tokenType(accessTokenType)
      .expiresIn(expiresIn)
      .scopes(scopes)
      .refreshToken(refreshToken)
      .additionalParameters(additionalParameters)
      .build();
```



```json
{
     "accessToken": {
          "tokenType": {
               "value": "Bearer"
          },
          "scopes": [
               "user_info"
          ],
          "tokenValue": "5b3d2ce87024ca03e0e3202ce0f615f1",
          "issuedAt": 1670684157755,
          "expiresAt": 1670770557755
     },
     "refreshToken": {
          "tokenValue": "bf03cec7eb91228a12038274df8e0d9e1e199420bcff7af9cda4c09f762f9d42",
          "issuedAt": 1670684157755
     },
     "additionalParameters": {
          "created_at": 1670681932
     }
}
```





`OAuth2AuthorizationCodeAuthenticationToken`:

```json
{
     "additionalParameters": {
          "created_at": 1670681932
     },
     "clientRegistration": {
          "registrationId": "gitee",
          "clientId": "b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85cxxxxxx",
          "clientSecret": "6176e926f9ce31d1008e8339b6d3fad1849bf3f8124c692355ec6e07efxxxxxx",
          "clientAuthenticationMethod": {
               "value": "client_secret_basic"
          },
          "authorizationGrantType": {
               "value": "authorization_code"
          },
          "redirectUri": "{baseUrl}/login/oauth2/code/{registrationId}",
          "scopes": [
               "user_info"
          ],
          "providerDetails": {
               "authorizationUri": "https://gitee.com/oauth/authorize",
               "tokenUri": "https://gitee.com/oauth/token",
               "userInfoEndpoint": {
                    "uri": "https://gitee.com/api/v5/user",
                    "authenticationMethod": {
                         "value": "header"
                    },
                    "userNameAttributeName": "name"
               },
               "configurationMetadata": {}
          },
          "clientName": "Gitee"
     },
     "authorizationExchange": {
          "authorizationRequest": {
               "authorizationUri": "https://gitee.com/oauth/authorize",
               "responseType": {
                    "value": "code"
               },
               "clientId": "b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85xxxxxxx",
               "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
               "scopes": [
                    "user_info"
               ],
               "state": "FjPtf1-jguz9oYL7jB0Gl5l-m5aiGkdvCwkJBoe8Rcc=",
               "additionalParameters": {},
               "authorizationRequestUri": "https://gitee.com/oauth/authorize?response_type=code&client_id=b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c78xxxxx&scope=user_info&state=FjPtf1-jguz9oYL7jB0Gl5l-m5aiGkdvCwkJBoe8Rcc%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee",
               "attributes": {
                    "registration_id": "gitee"
               }
          },
          "authorizationResponse": {
               "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
               "state": "FjPtf1-jguz9oYL7jB0Gl5l-m5aiGkdvCwkJBoe8Rcc=",
               "code": "d68b35ed60e347c4e5ce369667fcb9b1a265376e37fe47c43af9d886e149xxxx"
          }
     },
     "accessToken": {
          "tokenType": {
               "value": "Bearer"
          },
          "scopes": [
               "user_info"
          ],
          "tokenValue": "5b3d2ce87024ca03e0e3202ce0f6xxxx",
          "issuedAt": 1670684874250,
          "expiresAt": 1670771274250
     },
     "refreshToken": {
          "tokenValue": "bf03cec7eb91228a12038274df8e0d9e1e199420bcff7af9cda4c09f762fxxxx",
          "issuedAt": 1670684874250
     },
     "authorities": [],
     "authenticated": true
}
```



这里还需要注意这个接口`OAuth2AccessTokenResponseClient`:

```java
public final class DefaultAuthorizationCodeTokenResponseClient
      implements OAuth2AccessTokenResponseClient<OAuth2AuthorizationCodeGrantRequest>
    
    
@FunctionalInterface
public interface OAuth2AccessTokenResponseClient<T extends AbstractOAuth2AuthorizationGrantRequest> {
	OAuth2AccessTokenResponse getTokenResponse(T authorizationGrantRequest);
}
```

这里将响应的结果丢给了`OAuth2AccessTokenResponse`



`authority`对象信息:

```json
[
     {
          "authority": "ROLE_USER",
          "attributes": {
               "id": 1596464,
               "login": "bb",
               "name": "b",
               "avatar_url": "https://foruda.gitee.com/avatar/1667523163cccccccc/1596464_bbbbbb.png",
               "url": "https://gitee.com/api/v5/users/bb",
               "html_url": "https://gitee.com/bb",
               "remark": "",
               "followers_url": "https://gitee.com/api/v5/users/bb/followers",
               "following_url": "https://gitee.com/api/v5/users/bb/following_url{/other_user}",
               "gists_url": "https://gitee.com/api/v5/users/bb/gists{/gist_id}",
               "starred_url": "https://gitee.com/api/v5/users/bb/starred{/owner}{/repo}",
               "subscriptions_url": "https://gitee.com/api/v5/users/bb/subscriptions",
               "organizations_url": "https://gitee.com/api/v5/users/bb/orgs",
               "repos_url": "https://gitee.com/api/v5/users/bb/repos",
               "events_url": "https://gitee.com/api/v5/users/bb/events{/privacy}",
               "received_events_url": "https://gitee.com/api/v5/users/bb/received_events",
               "type": "User",
               "bio": "",
               "public_repos": 8,
               "public_gists": 0,
               "followers": 0,
               "following": 2,
               "stared": 22,
               "watched": 49,
               "created_at": "2017-10-24T22:36:18+08:00",
               "updated_at": "2022-12-10T22:18:46+08:00"
          }
     },
     {}
]
```

![image-20221210235736418](C:%5CUsers%5Czhazha%5CAppData%5CRoaming%5CTypora%5Ctypora-user-images%5Cimage-20221210235736418.png)



`OAuth2LoginAuthenticationToken`:

```json
{
     "principal": {
          "authorities": [
               {
                    "authority": "ROLE_USER",
                    "attributes": {
                         "id": 1596464,
                         "login": "bb",
                         "name": "b",
                         "avatar_url": "https://foruda.gitee.com/avatar/1667523163808534539/1596464_bb_1667523163.png",
                         "url": "https://gitee.com/api/v5/users/bb",
                         "html_url": "https://gitee.com/bb",
                         "remark": "",
                         "followers_url": "https://gitee.com/api/v5/users/bb/followers",
                         "following_url": "https://gitee.com/api/v5/users/bb/following_url{/other_user}",
                         "gists_url": "https://gitee.com/api/v5/users/bb/gists{/gist_id}",
                         "starred_url": "https://gitee.com/api/v5/users/bb/starred{/owner}{/repo}",
                         "subscriptions_url": "https://gitee.com/api/v5/users/bb/subscriptions",
                         "organizations_url": "https://gitee.com/api/v5/users/bb/orgs",
                         "repos_url": "https://gitee.com/api/v5/users/bb/repos",
                         "events_url": "https://gitee.com/api/v5/users/bb/events{/privacy}",
                         "received_events_url": "https://gitee.com/api/v5/users/bb/received_events",
                         "type": "User",
                         "bio": "",
                         "public_repos": 8,
                         "public_gists": 0,
                         "followers": 0,
                         "following": 2,
                         "stared": 22,
                         "watched": 49,
                         "created_at": "2017-10-24T22:36:18+08:00",
                         "updated_at": "2022-12-10T22:18:46+08:00"
                    }
               },
               {}
          ],
          "attributes": {
               "id": 1596464,
               "login": "bb",
               "name": "b",
               "avatar_url": "https://foruda.gitee.com/avatar/1667523163808534539/1596464_bb_1667523163.png",
               "url": "https://gitee.com/api/v5/users/bb",
               "html_url": "https://gitee.com/bb",
               "remark": "",
               "followers_url": "https://gitee.com/api/v5/users/bb/followers",
               "following_url": "https://gitee.com/api/v5/users/bb/following_url{/other_user}",
               "gists_url": "https://gitee.com/api/v5/users/bb/gists{/gist_id}",
               "starred_url": "https://gitee.com/api/v5/users/bb/starred{/owner}{/repo}",
               "subscriptions_url": "https://gitee.com/api/v5/users/bb/subscriptions",
               "organizations_url": "https://gitee.com/api/v5/users/bb/orgs",
               "repos_url": "https://gitee.com/api/v5/users/bb/repos",
               "events_url": "https://gitee.com/api/v5/users/bb/events{/privacy}",
               "received_events_url": "https://gitee.com/api/v5/users/bb/received_events",
               "type": "User",
               "bio": "",
               "public_repos": 8,
               "public_gists": 0,
               "followers": 0,
               "following": 2,
               "stared": 22,
               "watched": 49,
               "created_at": "2017-10-24T22:36:18+08:00",
               "updated_at": "2022-12-10T22:18:46+08:00"
          }
     },
     "clientRegistration": {
          "registrationId": "gitee",
          "clientId": "b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a",
          "clientSecret": "6176e926f9ce31d1008e8339b6d3fad1849bf3f8124c692355ec6e07efa25241",
          "clientAuthenticationMethod": {
               "value": "client_secret_basic"
          },
          "authorizationGrantType": {
               "value": "authorization_code"
          },
          "redirectUri": "{baseUrl}/login/oauth2/code/{registrationId}",
          "scopes": [
               "user_info"
          ],
          "providerDetails": {
               "authorizationUri": "https://gitee.com/oauth/authorize",
               "tokenUri": "https://gitee.com/oauth/token",
               "userInfoEndpoint": {
                    "uri": "https://gitee.com/api/v5/user",
                    "authenticationMethod": {
                         "value": "header"
                    },
                    "userNameAttributeName": "name"
               },
               "configurationMetadata": {}
          },
          "clientName": "Gitee"
     },
     "authorizationExchange": {
          "authorizationRequest": {
               "authorizationUri": "https://gitee.com/oauth/authorize",
               "responseType": {
                    "value": "code"
               },
               "clientId": "b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a",
               "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
               "scopes": [
                    "user_info"
               ],
               "state": "JQ6LxN6nKuMm1N_koLhbNohRE2M4Ia_mp8w9fLB8XPY=",
               "additionalParameters": {},
               "authorizationRequestUri": "https://gitee.com/oauth/authorize?response_type=code&client_id=b99c3b81431764f6402e8a7ef90d15da5ccb1c657189bf4341b03f85c781082a&scope=user_info&state=JQ6LxN6nKuMm1N_koLhbNohRE2M4Ia_mp8w9fLB8XPY%3D&redirect_uri=http://localhost:8080/login/oauth2/code/gitee",
               "attributes": {
                    "registration_id": "gitee"
               }
          },
          "authorizationResponse": {
               "redirectUri": "http://localhost:8080/login/oauth2/code/gitee",
               "state": "JQ6LxN6nKuMm1N_koLhbNohRE2M4Ia_mp8w9fLB8XPY=",
               "code": "8476fbea204fe4c8ddad1998db3de95e7ef7292b1eea5e0130af1da5a987262d"
          }
     },
     "accessToken": {
          "tokenType": {
               "value": "Bearer"
          },
          "scopes": [
               "user_info"
          ],
          "tokenValue": "9fe30883b78e462783a1fb6dc43ae548",
          "issuedAt": 1670687488075,
          "expiresAt": 1670773888075
     },
     "refreshToken": {
          "tokenValue": "d8e80c6f006544b95ef8ead5833407ed65207a278e3b30dd02d9b5817742a5ce",
          "issuedAt": 1670687488075
     },
     "authorities": [
          {
               "authority": "ROLE_USER",
               "attributes": {
                    "id": 1596464,
                    "login": "bb",
                    "name": "b",
                    "avatar_url": "https://foruda.gitee.com/avatar/1667523163808534539/1596464_bb_1667523163.png",
                    "url": "https://gitee.com/api/v5/users/bb",
                    "html_url": "https://gitee.com/bb",
                    "remark": "",
                    "followers_url": "https://gitee.com/api/v5/users/bb/followers",
                    "following_url": "https://gitee.com/api/v5/users/bb/following_url{/other_user}",
                    "gists_url": "https://gitee.com/api/v5/users/bb/gists{/gist_id}",
                    "starred_url": "https://gitee.com/api/v5/users/bb/starred{/owner}{/repo}",
                    "subscriptions_url": "https://gitee.com/api/v5/users/bb/subscriptions",
                    "organizations_url": "https://gitee.com/api/v5/users/bb/orgs",
                    "repos_url": "https://gitee.com/api/v5/users/bb/repos",
                    "events_url": "https://gitee.com/api/v5/users/bb/events{/privacy}",
                    "received_events_url": "https://gitee.com/api/v5/users/bb/received_events",
                    "type": "User",
                    "bio": "",
                    "public_repos": 8,
                    "public_gists": 0,
                    "followers": 0,
                    "following": 2,
                    "stared": 22,
                    "watched": 49,
                    "created_at": "2017-10-24T22:36:18+08:00",
                    "updated_at": "2022-12-10T22:18:46+08:00"
               }
          },
          {}
     ],
     "details": {
          "remoteAddress": "127.0.0.1",
          "sessionId": "2C9A6826BD775356B0C3E5F6F49CD827"
     },
     "authenticated": true
}
```



最后就是跳转到默认的首页, 完事, 基本分析完毕



看起来好像很复杂


> 字数太多了, 下期再来改改 gitee 授权认证的代码, 现在的授权认证都是spring security默认配置的, 但实际上我们需要自定义, 在很多情况下
