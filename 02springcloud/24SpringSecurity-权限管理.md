---
title: "24SpringSecurity-权限管理"
date: 2022-11-29 00:00:24
categories: "springcloud"
tags: 
    - SpringSecurity
    - 源码分析
    - 过滤器
    - 权限
    - 权限管理
    - 授权
    - 鉴权
---



# 什么是权限管理?



权限管理就是配置 某个用户, 拥有什么权限, 可以访问什么资源, 这整个过程都需要管理

>  Spring security就两个核心，一个核心是认证，另一个核心就是授权。今天要讲的就是授权。



# Spring Security权限管理策略

从技术上来说，Spring Security中提供的权限管理功能主要有两种类型:

- 基于过滤器的权限管理(`FilterSecurityInterceptor` )。
- 基于`AOP`的权限管理(`MethodSecurityInterceptor` )。



基于**过滤器的权限管理**主要用来拦截`HTTP` 请求，拦截下来之后，**根据`HTTP`请求地址进行权限校验。**
基于**`AOP`的权限管理**则主要用来处理**方法级别的权限问题**。当需要调用某一个方法时，通过`AOP`将操作拦截下来，然后判断用户是否具备相关的权限，如果具备，则允许方法调用，否则禁止方法调用。
本章接下来的介绍都是基于这两种权限管理方式展开的。





# 权限管理核心概念

## 角色和权限



用户登录成功, 用户的信息都保存在 `Authentication` 变量中, 而获得用户的权限都需要调用该类的`Collection<? extends GrantedAuthority> getAuthorities();`函数, 不管你前面使用的是 `Http Basic认证`还是 `Http Digest认证`还是 `form 表单方式认证`, 鉴权都需要调用到上面的那个函数

> 无论何种方式认证, 都不影响鉴权



那么上面的 `getAuthorities`函数拿到的集合到底是角色还是权限呢?



从设计成层面看, 角色是一个权限集, 拥有对于某个个体的 **增 删 改 查** 中的某些权限(角色 一对多 权限)

但同时用一个权限也可能同时存在于多个角色中, 所以就变成了 **角色 多对多 权限**



在代码层面, 角色和权限没什么区别, 所以在 Spring Security 中, 角色还被特意加上了 ROLE_ 前缀, 跟权限做了区分, 但是在处理上, 他们是相同的, 没有任何的区别



至于在 `Authentication`的`getAuthorities`方法怎么区分角色和权限呢?

需要看具体情况而论

1. 如果 用户 <=> 权限 <=> 资源 , 那么该方法就返回 权限

2. 如果权限系统设计的比较复杂, 用户 <=> 角色 <=> 权限 <=> 资源 , 那么该方法还是返回的权限, 只不过, 此时需要自定义 角色对象

   > 废话, `getAuthorities` 就英文单词而言就是权限



在 Spring Security中, 只有权限, 没有角色, 权限和角色只不过是一个字符串而已, Spring Security为了区分角色和权限, 在角色前面加上 `ROLE_`做区分

![image-20221130190835611](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211301908694.png)



所以你同时调用 

![image-20221130190912455](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211301909520.png)

后面的`authorities`将会替换掉前面的`roles`

```java
@Test
public void test01() throws Exception {
   UserDetails userDetails = User.withUsername("root")
         .password("123456")
         .roles("ADMIN")
         .authorities("admin")
         .build();
   System.out.println(userDetails);
}
```



打印出来的结果是:

```sh
org.springframework.security.core.userdetails.User [Username=root, Password=[PROTECTED], Enabled=true, AccountNonExpired=true, credentialsNonExpired=true, AccountNonLocked=true, Granted Authorities=[admin]]
```



`admin` 是小写的, 而不是大写的

调换下顺序, 

```java
@Test
public void test01() throws Exception {
   UserDetails userDetails = User.withUsername("root")
         .password("123456")
         .authorities("admin")
         .roles("ADMIN")
         .build();
   System.out.println(userDetails);
}
```

结果又变成这样:

```sh
org.springframework.security.core.userdetails.User [Username=root, Password=[PROTECTED], Enabled=true, AccountNonExpired=true, credentialsNonExpired=true, AccountNonLocked=true, Granted Authorities=[ROLE_ADMIN]]
```

大写的, 还给你添加上了 `ROLE_`前缀



所以由于没有角色这个概念, 所以你在比较复杂的环境下 `用户 <=> 角色 <=> 权限 <=> 资源`

你需要主动去创建角色对象



一个角色拥有多个权限

```java
@Data
public class Role implements GrantedAuthority {
   // 这是角色名
   private String name;
   // 这是权限, 多个权限
   private List<SimpleGrantedAuthority> allowedOperations = new ArrayList<>();
   
   // 获得角色名
   @Override
   public String getAuthority() {
      return this.name;
   }
}
```



一个用户拥有多个角色, 一个角色拥有多个权限

```java
@Data
public class User implements UserDetails {
   // 一个用户多个角色
   private List<Role> roles = new ArrayList<>();
   
   // 一个角色多个权限
   @Override
   public Collection<? extends GrantedAuthority> getAuthorities() {
      ArrayList<SimpleGrantedAuthority> authorities = new ArrayList<>();
      for (Role role : roles) {
         authorities.addAll(role.getAllowedOperations());
      }
      return authorities.stream().distinct().collect(Collectors.toList());
   }
}
```



## 角色继承



角色是可以继承的, 比如 老师角色可以被班主任角色继承



Spring Security中通过`RoleHierarchy`接口实现角色继承功能

```java
public interface RoleHierarchy {
   Collection<? extends GrantedAuthority> getReachableGrantedAuthorities(
         Collection<? extends GrantedAuthority> authorities);
}
```

`RoleHierarchy`中只有一个`getReachableGrantedAuthorities`方法，该方法返回用户真正“可触达”的权限。举个简单例子，假设用户定义了`ROLE_ADMIN`继承自 `ROLE_USER`，`ROLE_USER`继承自`ROLE_GUEST`，现在当前用户角色是`ROLE_ADMIN`，但是它实际可访问的资源也包含`ROLE_USER`和`ROLE_GUEST`能访问的资源.`getReachableGrantedAuthorities`方法就是根据当前用户所具有的角色，从角色层级映射中解析出用户真正“可触达”的权限。



`RoleHierarchy`只有一个实现类`RoleHierarchyImpl`，开发者一般通过`RoleHierarchyImpl`类来定义角色的层级关系,如下面代码表示:

```java
@Test
void roleHierarchy() {
    RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
    roleHierarchy.setHierarchy("ROLE_ADMIN > ROLE_USER > ROLE_GUEST");
    System.err.println(roleHierarchy.getReachableGrantedAuthorities(List.of(new SimpleGrantedAuthority("ROLE_USER")))); // [ROLE_USER, ROLE_GUEST]
    System.err.println(roleHierarchy.getReachableGrantedAuthorities(List.of(new SimpleGrantedAuthority("ROLE_GUEST")))); // [ROLE_GUEST]
    System.err.println(roleHierarchy.getReachableGrantedAuthorities(List.of(new SimpleGrantedAuthority("ROLE_ADMIN")))); // [ROLE_USER, ROLE_GUEST, ROLE_ADMIN]
}
```

说白了, 就是一个分组对象



在项目中一般这么用?



```java
@Configuration
public class RoleConfig {
   
   @Bean
   public RoleHierarchy roleHierarchy() {
      RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
      roleHierarchy.setHierarchy("ROLE_ADMIN > ROLE_USER > ROLE_GUEST");
      return roleHierarchy;
   }
   
}
```



我感觉也不是很方便的样子



## 两种处理器



前面我们讲了，Spring Security中提供的权限管理功能主要有两种类型:

基于过滤器的权限管理(`FilterSecurityInterceptor`）和基于`AOP`的权限管理(`MethodSecurityInterceptor`)。

无论是哪种，都涉及一个前置处理器和后置处理器。

在基于过滤器的权限管理中，请求首先到达过滤器`FilterSecurityInterceptor`，在其执行过程中，首先会由前置处理器去判断发起当前请求的用户是否具备相应的权限，如果具备，则请求继续向下走，到达目标方法并执行完毕。在响应时，又会经过 `FilterSecurityInterceptor`过滤

器，此时由后置处理器再去完成其他收尾工作。在基于过滤器的权限管理中，后置处理器一般是不工作的。这也很好理解，因为基于过滤器的权限管理，实际上就是拦截请求`URL`地址，这种权限管理方式粒度较粗，而且过滤器中拿到的是响应的`HttpServletResponse`对象，对其所返回的数据做二次处理并不方便。



在基于方法的权限管理中，目标方法的调用会被 `MethodSecurityInterceptor`拦截下来，实现原理当然就是大家所熟知的`AOP`机制。当目标方法的调用被`MethodSecurityInterceptor`拦截下之后，在其`invoke`方法中首先会由前置处理器去判断当前用户是否具备调用目标方法所需要的权限，如果具备，则继续执行目标方法。当目标方法执行完毕并给出返回结果后，在`MethodSecurityInterceptor#invoke`方法中，由后置处理器再去对目标方法的返回结果进行过滤或者鉴权，然后在`invoke`方法中将处理后的结果返回。
可以看到，无论是基于过滤器的权限管理还是基于方法的权限管理，前置处理器都是重中之重，两者都会用到。而后置处理器则只是在基于方法的权限管理中会用到。



### 前置处理器



#### 投票器



用于判断 `url`请求或者方法 是否有权限



如下图所示就是授权的简单过程: 

![授权过程](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302026598.png)



```java
public interface AccessDecisionVoter<S> {
   // 通过
   int ACCESS_GRANTED = 1;
   // 弃权
   int ACCESS_ABSTAIN = 0;
   // 拒绝
   int ACCESS_DENIED = -1;
   // 是否处理ConfigAttribute
   boolean supports(ConfigAttribute attribute);
   // 是否支持处理受保护的对象
   boolean supports(Class<?> clazz);
   // 获取用户持有的权限
   // 受保护的对象, 可以是 url(FilterInvocation) 也可以是 方法(MethodInvocation)
   // 访问受保护对象所需的权限
   int vote(Authentication authentication, S object, Collection<ConfigAttribute> attributes);

}
```



![image-20221130203443286](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302034353.png)

- `RoleVoter`: `RoleVoter`是根据登录主体的角色进行投票，即判断当前用户是否具备受保护对象所需要的角色。需要注意的是，默认情况下角色需以“`ROLE_`”开始，否则 `supports`方法直接返回`false`，不进行后续的投票操作。
- `RoleHierarchyVoter`: `RoleHierarchyVoter`继承自`RoleVoter`，投票逻辑和`RoleVoter`一致，不同的是`RoleHierarchyVoter`支持角色的继承，它通过`RoleHierarchylmpl`对象对用户所具有的角色进行解析，获取用户真正“可触达”的角色;而 `RoleVoter`则直接调用`authentication.getAuthorities()`方法获取用户的角色。
- `WebExpressionVoter`:基于URL地址进行权限控制时的投票器（支持`SpEL`)。
- `Jsr250Voter`:处理`JSR-250`权限注解的投票器，如`@PermitAll`、`@DenyAll`等。
- `AuthenticatedVoter`: `AuthenticatedVoter`用于判断当前用户的认证形式，它有三种取值:`IS_AUTHENTICATED_FULLY` 、`IS_AUTHENTICATED_REMEMBERED`以及`IS_AUTHENTICATED_ANONYMOUSLY`。其中:`IS_AUTHENTICATED_FULLY` 要求当前用户既不是匿名用户也不是通过`RememberMe`进行认证 ;`IS_AUTHENTICATED_REMEMBERED`则在前者的基础上,允许用户通过`RememberMe`进行认证;`IS_AUTHENTICATED_ANONYMOUSLY`则允许当前用户通过`RememberMe`认证，也允许当前用户是匿名用户。
- `AbstractAclVoter`:基于`ACL`进行权限控制时的投票器。这是一个抽象类，没有绑定到具体的`ACL`系统(关于`ACL`，后面会做详细介绍)）。
- `AclEntryVoter`: `AcIEntryVoter`继承自`AbstractAclVoter`，基于`Spring Security`提供的`ACL`权限系统的投票器。
- `PreInvocationAuthorizationAdviceVoter`: 处理`@PreFilter`和`@PreAuthorize`注解的投票器。



> 投票结果并非最终结果(通过或拒绝),最终结果还要看决策器(`AccessDecisionManager`)。



#### 决策器



决策器由`AccessDecisionManager`负责，`AccessDecisionManager` 会同时管理多个投票器，由`AccessDecisionManager`调用投票器进行投票，然后根据投票结果做出相应的决策，所以我们将`AccessDecisionManager`也称作是一个决策管理器。我们来看一下它的源码:

```java
public interface AccessDecisionManager {
   void decide(Authentication authentication, Object object, Collection<ConfigAttribute> configAttributes)
         throws AccessDeniedException, InsufficientAuthenticationException;
   boolean supports(ConfigAttribute attribute);
   boolean supports(Class<?> clazz);
}
```

- `decide`方法: 是核心的决策方法,在这个方法中判断是否允许当前URL或者方法的调用，如果不允许，则会抛出`AccessDeniedException`异常。
- `supports(ConfigAttribute)`方法: 用来判断是否支持处理`ConfigAttribute`对象。
- `supports(Class)`方法: 用来判断是否支持当前安全对象。



![image-20221130210312101](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302103203.png)



从图中可以看出，`AccessDecisionManager`有一个实现类`AbstractAccessDecisionManager`,一个`AbstractAccessDecisionManager`对应多个投票器。多个投票器针对同一个请求可能会给出不同的结果，那么听谁的呢?这就要看决策器了。

- `AffirmativeBased`:一票通过机制，即只要有一个投票器通过就可以访问（默认即此)。
- `UnanimousBased`:一票否决机制，即只要有一个投票器反对就不可以访问。
- `ConsensusBased`:少数服从多数机制。如果是平局并且至少有一张赞同票，则根据`allowIfEqualGrantedDeniedDecisions`参数的取值来决定，如果该参数取值为true，则可以访问，否则不可以访问。

这是Spring Security 中提供的三个决策器，如果这三个决策器无法满足需求，开发者也可以自定义类继承自`AbstractAccessDecisionManager`实现自己的决策器。
这就是前置处理器中的大致逻辑，无论是基于`URL`地址的权限管理，还是基于方法的权限管理,都是在前置处理器中通过`AccessDecisionManager`调用`AccessDecisionVoter`进行投票,进而做出相应的决策。



#### 后置处理器



后置处理器一般只在基于方法的权限控制中会用到，当目标方法执行完毕后，通过后置处理器可以对目标方法的返回值进行权限校验或者过滤。
后置处理器由`AfterInvocationManager` 负责，我们来看一下它的源码:

```java
public interface AfterInvocationManager {

   Object decide(Authentication authentication, Object object, Collection<ConfigAttribute> attributes,
         Object returnedObject) throws AccessDeniedException;
   boolean supports(ConfigAttribute attribute);
   boolean supports(Class<?> clazz);
}
```

`AfterInvocationManager`和`AccessDecisionManager`的源码高度相似，主要的区别在于decide方法的参数和返回值。当后置处理器执行时，被权限保护的方法已经执行完毕，后置处理器主要是对执行的结果进行过滤，所以decide方法中有一个`returnedObject`参数，这就是目标方法的执行结果，decide方法的返回值就是对`returnedObject`对象进行过滤/鉴权后的结果。
我们来看官方提供的一幅`AfterInvocationManager`类图

![image-20221130210903805](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302109902.png)



![image-20221130211204894](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302112978.png)



有没有感觉眼熟?这就是`AuthenticationManager`,`ProviderManager`以及`AuthenticationProvider`的翻版。
`AfterInvocationManager`只有一个实现类`AfterInvocationProviderManager` ,一个`AfterInvocationProviderManager`关联多个`AfterInvocationProvider`。在`AfterInvocationManager`的decide 以及 supports方法执行时，都是遍历`AfterInvocationProvider`并执行它里边对应的方法。

`AfterInvocationProvider`有多个不同的实现类，常见到的是`PostInvocationAdviceProvider`,该类主要用来处理@`PostAuthorize`和`@PostFilter` 注解配置的过滤器。另外还有`AbstractAclProvider`主要用来处理`ACL`中的验证逻辑，它有两个子类，`AclEntryAfterInvocationProvider`用来进行权限校验，`AclEntryAfterInvocationCollectionFilteringProvider`则用来做集合/数组过滤(官方未给出该类的类图，读者可以查看源码）。
这就是Spring Security 中提供的后置处理器。



### 权限元数据



这一小节主要介绍`ConfigAttribute`和 `SecurityMetadataSource`。



#### `ConfigAttribute`



在具体的投票方法 `vote` 中，受保护对象所需要的权限保存在一个`Collection<ConfigAttribute>`集合中，集合中的对象是`ConfigAttribute`，而不是我们所熟知的`GrantedAuthority`，那么这里就需要和大家介绍一下`ConfigAttribute`。
`ConfigAttribute`用来存储与安全系统相关的配置属性，也就是系统关于权限的配置，通过`ConfigAttribute`来存储，我们来看一下 `ConfigAttribute`接口，代码如下:

```java
public interface ConfigAttribute extends Serializable {
   String getAttribute();
}
```

该接口只有一个`getAttribute`方法返回具体的权限字符串,而 `GrantedAuthority`中则是通过`getAuthority`方法返回用户所具有的权限,两者返回值都是字符串。所以虽然是`ConfigAttribute`和`GrantedAuthority` 两个不同的对象，但是最终是可以比较的。

![image-20221130223507789](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302235894.png)

接口就不做过多介绍了，主要来说一下最终的五个比较关键的实现类（接下来涉及的一些注解，会在本章后面做详细介绍）:

- `WebExpressionConfigAttribute`:如果用户是基于URL地址来控制权限并且支持`SpEL`，那么默认配置的权限控制表达式最终会被封装为`WebExpressionConfigAttribute`对象。
- `SecurityConfig` :如果用户使用了`@Secured`注解来控制权限，那么配置的权限就会被封装为`SecurityConfig`对象。
- `Jsr250SecurityConfig`:如果用户使用了`JSR-250`相关的注解来控制权限（如`@PermitAll、@DenyAll` )，那么配置的权限就会被封装为`Jsr250SecurityConfig`对象。
- `PreInvocationExpressionAttribute`:如果用户使用了`@PreAuthorize`、`@PreFilter`注解来控制权限，那么相关的配置就会被封装为`PreInvocationExpressionAttribute`对象。
- `PostInvocationExpressionAttribute`:如果用户使用了`@PostAuthorize、@PostFilter`注解来控制权限，那么相关的配置就会被封装为`PostInvocationExpressionAttribute`对象。



可以看到，针对不同的配置方式，配置数据会以不同的`ConfigAttribute`对象存储。



#### `SecurityMetadataSource`

当投票器在投票时，需要两方面的权限:其一是当前用户具备哪些权限;其二是当前访问的URL或者方法需要哪些权限才能访问。投票器所做的事情就是对这两种权限进行比较。
用户具备的权限保存在`authentication`中，那么当前访问的`URL`或者方法所需要的权限如何获取呢?这就和 `SecurityMetadataSource`有关了。
从字面上来理解，`SecurityMetadataSource`就是安全元数据源，`SecurityMetadataSource`所做的事情，就是提供受保护对象所需要的权限。例如，用户访问了一个URL地址，该URL地址需要哪些权限才能访问?这个就由`SecurityMetadataSource`来提供。
`SecurityMetadataSource`本身只是一个接口，我们来看一下它的源码:

```java
public interface SecurityMetadataSource extends AopInfrastructureBean {
   Collection<ConfigAttribute> getAttributes(Object object) throws IllegalArgumentException;
   Collection<ConfigAttribute> getAllConfigAttributes();
   boolean supports(Class<?> clazz);
}
```

这里只有三个方法:

- `getAttributes`:根据传入的安全对象参数返回其所需要的权限。如果受保护的对象是一个`URL`地址，那么传入的参数`object` 就是一个`FilterInvocation`对象;如果受保护的是一个方法，那么传入的参数`object` 就是一个`MethodInvocation`对象。
- `getAllConfigAttributes`: `getAllConfigAttributes`方法返回所有的角色/权限，以便验证是否支持。不过这个方法并不是必需的，也可以直接返回null。
- `supports`:返回当前的`SecurityMetadataSource`是否支持受保护的对象如`FilterInvocation`或者`MethodInvocation`。

![image-20221130223923371](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302239508.png)

由图中可以看到，直接继承自`SecurityMetadataSource`的接口主要有两个:`FilterInvocationSecurityMetadataSource`和 `MethodSecurityMetadataSource`。

- `FilterInvocationSecurityMetadataSource`:这是一个空接口，更像是一个标记。如果被保护的对象是一个URL地址，那么将由`FilterInvocationSecurityMetadataSource`的实现类提供访问该`URL`地址所需要的权限。
- `MethodSecurityMetadataSource`:这也是一个接口，如果受保护的对象是一个方法，那么将通过`MethodSecurityMetadataSource`的实现类来获取受保护对象所需要的权限。



`FilterInvocationSecurityMetadataSource`有一个子类`DefaultFilterInvocationSecurityMetadataSource`，该类中定义了一个如下格式的`Map`集合:

`private final Map<RequestMatcher，Collection<ConfigAttribute>> requestMap;`

可以看到，在这个`Map`集合中，`key`是一个请求匹配器，`value`则是一个权限集合，也就是说`requestMap`中保存了请求`URL`和其所需权限之间的映射关系。

在 Spring Security中，如果直接在`configure(HttpSecurity)`方法中配置`URL`请求地址拦截，像下面这样:

```java
http.authorizeRequests()
.antMatchers("/admin/**").hasRole("admin")
.antMatchers("/user/**").access("hasRole('user')").anyRequest().access("isAuthenticated()")
```

这段配置表示访问`/admin/**`格式的`URL`地址需要`admin`角色，访问`/user/*`格式的 `URL`地址需要`user` 角色，其余地址认证后即可访问。这段请求和权限之间的映射关系，会经过`DefaultFilterInvocationSecurityMetadataSource` 的子类 `ExpressionBasedFilterInvocationSecurityMetadataSource`进行处理，并最终将映射关系保存到`requestMap`变量中，以备后续使用。
在实际开发中，`URL`地址以及访问它所需要的权限可能保存在数据库中，此时我们可以自定义类实现`FilterInvocationSecurityMetadataSource`接口,然后重写里边的`getAttributes`方法，在`getAttributes`方法中，根据当前请求的`URL`地址去数据库中查询其所需要的权限，然后将查询结果封装为相应的`ConfigAttribute`集合返回即可。
如果是基于方法的权限管理，那么对应的 `MethodSecurityMetadataSource`实现类就比较多了:

- `PrePostAnnotationSecurityMetadataSource`:`@PreAuthorize、@PreFilter、@PostAuthorize、@PostFilter` 四个注解所标记的权限规则，将由`PrePostAnnotationSecurityMetadataSource`负责提供。
- `SecuredAnnotationSecurityMetadataSource`: `@Secured`注解所标记的权限规则，将由`SecuredAnnotationSecurityMetadataSource`负责提供。
- `MapBasedMethodSecurityMetadataSource`:基于`XML`文件配置的方法权限拦截规则（基于`sec:protect`节点)，将由`MapBasedMethodSecurityMetadataSource`负责提供。
- `Js250MethodSecurityMetadataSource`:`JSR-250`相关的注解（如`@PermitAll、@DenyAll` )所标记的权限规则，将由`Jsr250MethodSecurityMetadataSource`负责提供。



这就是`SecurityMetadataSource`的作用。总之，不同的权限拦截方式都对应了一个`SecurityMetadataSource`实现类，请求的 `URL`或者方法需要什么权限，调用`SecurityMetadataSourcettgetAttributes` 方法就可以获取到。



### 权限表达式



`Spring Security 3.0`引入了`SpEL`表达式进行权限配置，我们可以在请求的`URL`或者访问的方法上，通过`SpEL`来配置需要的权限。
内置的权限表达式如表所示。

| 函数名                                                       | 函数介绍                                                   |
| ------------------------------------------------------------ | ---------------------------------------------------------- |
| `hasRole(String role)`                                       | 当前用户是否具备指定角色                                   |
| `hasAnyRole(String...roles)`                                 | 当前用户是否具备指定角色中的任意一个                       |
| `hasAuthority(String authority)`                             | 当前用户是否具备指定的权限                                 |
| `hasAnyAuthority(String...authorities)`                      | 当前用户是否具备指定权限中的任意一个                       |
| `principal`                                                  | 代表当前登录主体 `Principal`                               |
| `authentication`                                             | 这个是从`SecurityContext`中获取到的 `Authentication`对象   |
| `permitAll`                                                  | 允许所有的请求/调用                                        |
| `denyAll`                                                    | 拒绝所有的请求/调用                                        |
| `isAnonymous`                                                | 当前用户是否是一个匿名用户                                 |
| `isRememberMe`                                               | 当前用户是否是通过`RememberMe`自动登录                     |
| `isAuthenticated`                                            | 当前用户是否已经认证成功                                   |
| `isFullyAuthenticated`                                       | 当前用户是否既不是匿名用户又不是通过`RememberMe`自动登录的 |
| `hasPermission(Object target, Object permission)`            | 当前用户是否具备指定目标的指定权限                         |
| `hasPermission(Object targetld,String targetType, Object permission)` | 当前用户是否具备指定目标的指定权限                         |
| `hasIpAddress(String ipAddress)`                             | 当前请求`IP`地址是否为指定`IP`                             |



这是Spring Security内置的表达式，一般来说就足够使用了。如果这些内置的表达式无法满足项目需求，开发者也可以自定义表达式，后面会介绍自定义表达式的方式。
Spring Security中通过`SecurityExpressionOperations` 接口定义了基本的权限表达式，代码如下:



```java
public interface SecurityExpressionOperations {
   Authentication getAuthentication();
   boolean hasAuthority(String authority);
   boolean hasAnyAuthority(String... authorities);
   boolean hasRole(String role);
   boolean hasAnyRole(String... roles);
   boolean permitAll();
   boolean denyAll();
   boolean isAnonymous();
   boolean isAuthenticated();
   boolean isRememberMe();
   boolean isFullyAuthenticated();
   boolean hasPermission(Object target, Object permission);
   boolean hasPermission(Object targetId, String targetType, Object permission);
}
```

返回值为`boolean`类型的就是权限表达式，如果返回 `true`，则表示权限校验通过，否则表示权限校验失败。

![image-20221130225708370](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211302257527.png)



#### `SecurityExpressionRoot`

`SecurityExpressionRoot`对 `SecurityExpressionOperations` 接口做了基本的实现，并在此基础上增加了`principal`。
接口的实现原理都很简单，这里就不展示源码了，我们说一下实现思路。



`hasAuthority`、`hasAnyAuthority`、`hasRole` 以及 `hasAnyRole` 四个方法主要是将传入的参数和 `authentication`对象中保存的用户权限进行比对，如果用户具备相应的权限就返回`true`，否则返回`false`。`permitAll` 方法总是返回`true`，而 `denyAll` 方法总是返回`false`。`isAnonymous`、`isAuthenticated`、`isRememberMe` 以及 `isFullyAuthenticated` 四个方法则是根据对`authentication`对象的分析，然后返回 `true`或者`false`。最后的 `hasPermission`则需要调用`PermissionEvaluator`中对应的方法进行计算，然后返回`true`或者`false`。
`SecurityExpressionRoot`中定义的表达式既可以在基于URL地址的权限管理中使用，也可以在基于方法的权限管理中使用。

#### `WebSecurityExpressionRoot`

`WebSecurityExpressionRoot`继承自`SecurityExpressionRoot`，并增加了`hasIpAddress`方法，用来判断请求的`IP`地址是否满足要求。
在Spring Security中，如果我们的权限管理是基于URL地址的，那么使用的就是`WebSecurityExpressionRoot`，换句话说，这时可以使用`hasIpAddress`表达式。

#### `MethodSecurityExpressionOperations`

`MethodSecurityExpressionOperations`定义了基于方法的权限管理时一些必须实现的接口，主要是参数对象的`get/set`、返回对象的`get/set`以及返回受保护的对象。

#### `MethodSecurityExpressionRoot`

`MethodSecurityExpressionRoot` 实现了`MethodSecurityExpressionOperations`接口,并对其定义的方法进行了实现。`MethodSecurityExpressionRoot`虽然也继承自`SecurityExpressionRoot`，但是并未扩展新的表达式，换句话说，`SecurityExpressionRoot`中定义的权限表达式在方法上也可以使用，但是`hasIpAddress`不可以在方法上使用。





