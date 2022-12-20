---
title: "12SpringSecurity-框架（二）"
date: 2022-11-15 09:44:46
categories: "springcloud"
tags: 
    - SpringSecurity
    - 认证
    - 登录
    - 角色
    - 源码分析
    - 过滤器
    - 框架
theme: nico
---





# `SpringSecurity`的框架



## 架构图



> 小白：”为什么需要关注ss的框架？“
>
> 小黑：”我们可以更加了解ss的底层原理“
>
> 小黑：“客户端发送请求到服务端服务端需要去拦截客户的请求，然后通过这些请求判断出哪些请求可以通过，哪些请求就要被拦截接下来“
>
> 小白：“明白，那跟ss什么有关系？”
>
> 小黑：“ Spring security说白了就是一个拦截器，这个拦截器更细分一点，还有拦截器的集合(拦截器链)，spring security里面存放可以存放很多很多这样的集合”
>
> 小白：“嗯嗯”



![filterchainproxy](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202240547.png)



> 小黑：”我们来看下上面的那张图片，我们会发现左边部分无外乎是个`Servlet`过滤器链，而我们的ss过滤器就是其其中的一个过滤器“
>
> 小黑：”`Spring`通过`DelegatingFilterProxy`类将`servlet filter`加入到`spring`容器中，好让`spring`容器能够控制`servlet filter`的生命周期“
>
> 小白：”`servlet filter`声明周期？不是属于`Servlet`容器管理么？“
>
> 小黑：”是的，`Spring`容器没办法管理`Servlet`的`Filter`，所以才需要依靠`DelegatingFilterProxy`“
>
> 小黑：”`DelegatingFilterProxy`扮演者桥接的角色“
>
> 小白：”嗯嗯，那右边呢？“
>
> 小黑：”右边就是我们上面所说的过滤器集合，或者更专业的说叫’过滤器链‘“
>
> 小黑：”ss可以拥有很多很多的‘过滤器链’“
>
> 小白：”那要怎么使用上这些过滤器链呢？“
>
> 小黑：”我们来看下面这张图“



![image-20221218013231971](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202239506.png)



> 小黑：”看到了吗？上面的红色部分就是一把钥匙，这把钥匙对应着我们客户请求的URL地址，只要匹配上这个地址，那么这位客户的请求就会走这个过滤器链，而不是走其他过滤器链“
>
> 小黑：”专业点，这个钥匙名字叫匹配器，spring security里面存放了很多很多这种类型的匹配器“
>
> 小黑：“如果客户的请求同时满足两个匹配器，spring security不能同时匹配多个过滤系列，那么此时决定走哪一个过滤器链就需要看过滤器链的顺序了”
>
> 小黑：“所以在spring security中，过滤器的顺序比较重要，这一点你要尤为注意”
>
> 小白：”好的，我知道了“

![image-20221218013821193](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202239507.png)



![在这里插入图片描述](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202240211.png)



> 小白：”那还有什么别的需要注意的地方么？“
>
> 小黑：”从架构层面看，只要了解到这里就可以了“



## 核心类



### SecurityContextHolder



> 小白：”那我们在编程的过程中，能够遇到哪些ss的核心类？“
>
> 小黑：”首先应该是最最核心的对象`SecurityContextHolder`“
>
> 小白：”这个对象有什么用呢？“
>
> 小黑：”主要存储用户认证后的信息，还有在授权时需要从中读取到用户的授权，也需要借助这个类“

![securitycontextholder](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202240388.png)

> 小白：”怎么说？“
>
> 小黑：”看上图中三个白色小长方形，分别是用户名，密码和权限。最右边的那个`authorities`是个集合，存储了当前用户所拥有的所有权限，到时候可以拿去和资源所持有的权限进行比较，如果相同的话，当前用户才能够访问该资源“
>
> 小白：”那`Authentication`呢？“
>
> 小黑：”这就是个接口，而且是一个比较核心的接口，主要就是提供像那三个小长方形`Principal`, `Credentials`和`Authorities`的增查操作“
>
> 小白：”`SecurityContext`呢？“
>
> 小黑：”同上，修改`Authentication`用的“
>
> 小白：”核心类`SecurityContextHolder`？“
>
> 小黑：”这个对象内部存放了一个策略类，该策略类存在三种类型`ThreadLocalSecurityContextHolderStrategy`，`InheritableThreadLocalSecurityContextHolderStrategy`和`GlobalSecurityContextHolderStrategy`“
>
> 小黑：”第一个基于`ThreadLocal`，第二个也是`ThreadLocal`但是多了个父子线程继承的功能，第三个是纯内存类“



### GrantedAuthority



> 小白：“对了，我在`Authentication`接口中看到了`GrantedAuthority`对象，这又是干什么的？”
>
> 小黑：“前面不是说了么？权限对象的接口，`Authentication`相当于你就是用户，那么你就必须存在权限，而用户和权限的关系通常是多对多”
>
> 小白：“不是还有个角色么？”
>
> 小黑：“在spring security中权限和角色有的时候是同一种东西”
>
> 小白：“那为什么还要有角色和权限之分呢？”
>
> 小黑：“是这样的，如果你的系统比较大的话，那么权限将会有无数条，所以你需要有一个集合，这个集合被叫做角色。而角色可以进行继承，角色与角色之间比如管理员跟用户管理员是可以继承用户的角色的，又比如。老师跟校长。校长可以继承老师的角色。”
>
> 小黑：“这种被叫做基于角色访问控制，base-role access control，还有一种叫做 access control list 访问控制列表的存在，不过这种很少使用了”
>
> 小白：“嗯嗯，ss要怎么区分是角色还是权限呢？”
>
> 小黑：“在spring security角色。通常会被加上一个前缀‘`ROLE_`’“
>
> 小白：”那我要怎么去控制用户的权限呢？比如说给某个用户加上一些权限或者删除一些权限之类的？“
>
> 小黑：”在实际应用中，数据库会有用户表，角色表，还有权限表。用户表跟角色表是多对多关系, 然后角色表跟权限表也是关联的，也是多对多关系. 所以你需要修改权限的话，只需要修改数据库表结构，这个机会只存在于登陆的时候，因为在登陆完毕之后，用户数据就会被缓存在`SecurityContextHolder`上下文中。“
>
> 小白: "那spring security中应该会有提供你一个读取用户信息的接口吧? 因为我发现他会有从内存中读取的情况，或者从数据库中读取的情况，又或者从redis缓存中读取的情况吧?"
>
> 小黑: "是的，spring security是专门提供过这样一个接口"



```java
public interface UserDetailsService {
   UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```



> 小黑: "用户只需要实现上面这个接口，就可以自定义实获取的用户名和密码进行比较。等你拿着我们的用名密码，接着从request中获取用户名密码进行比较就可以了。"



```java
public class MybatisUserDetailsService implements UserDetailsService {

    @Resource
    private UsersMapper usersMapper;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        Users users = usersMapper.loadUserByUsername(username);
        if (null == users) {
            throw new UsernameNotFoundException(username);
        }
        return users;
    }
}
```

> 小白: "嗯，好像还缺点什么，这个实现类现在要怎么加入到spring security的执行过程中呢？"
>
> 小黑: "那就涉及到我们接下来要介绍的这两个类了 `Manager`和`Provider`"

### AuthenticationManager



> 小白：”这个类又是啥？“
>
> 小黑: "认证呗, 其实这个类不是那么重要，重要的是它的一个子类`ProviderManager`"
>
> 小黑: "这个子类的功能类似于一个集合。`ProviderManager` 使用一组`AuthenticationProvider`, 也可以再附加一个双亲认证管理器`AuthenticationManager`来完成对一个认证请求，也就是一个认证令牌对象`authentication`的认证。`ProviderManager`的认证过程也会发布相应的认证成功/异常事件。"



![providermanager](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202241937.png)



![providermanager parent](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202241661.png)





> 小黑: "事实上，多个`ProviderManager`可能共享同一个`parent`。这种情况通常存在于多个`SecurityFilterChain`的过程。"



![providermanagers parent](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202241430.png)



### AuthenticationProvider



> 小白: "嗯，我已经知道`manager`的功能是什么的。那`provider`的要怎么实现呢？"
>
> 小黑: "我们先看一下的`Provider`接口。"

```java
public interface AuthenticationProvider {
   Authentication authenticate(Authentication authentication) throws AuthenticationException;
   boolean supports(Class<?> authentication);
}
```

> 小白: "哦，看这个接口的两个方法，我大概知道怎么玩的。`supports`这个方法相当于匹配器。`authenticate`这个方法相当于匹配完成后执行的认证功能方法。"
>
> 小黑: "它的参数是一个接口，根据这个接口实现的不同类都会有不同的`Provider`。"
>
> 小黑: "比如: `AbstractUserDetailsAuthenticationProvider`的`supports`方法"

```java
@Override
public boolean supports(Class<?> authentication) {
   return (UsernamePasswordAuthenticationToken.class.isAssignableFrom(authentication));
}
```



> 小黑: "`UsernamePasswordAuthenticationToken`实现于`Authentication`, 用户如果想实现自己的累，那么就可以实现一个属于自己的`Authentication`。然后在所谓的匹配方法`supports`调用`isAssignableFrom`方法"
>
> 小黑: "这样只要用户自定义一个属于自己的`Authentication`然后作为`Provider`参数传送过来的是我们自定义的`Authentication`实现类的话，就会执行我们实现的认证器。"
>
> 小黑: "具体的方法你可以去参考`DaoAuthenticationProvider`"



### AuthenticationEntryPoint

```java
public interface AuthenticationEntryPoint {
   void commence(HttpServletRequest request, HttpServletResponse response, AuthenticationException authException)
         throws IOException, ServletException;
}
```

> 小白: "那上面这个接口有什么作用呢？"
>
> 小黑: "从类名分析, 它是一个认证入口点, 意味着这个接口在认证的时候, 将会被调用, 再从接口的方法入手，看到`request`跟`response`这两个参数的话，我们就知道这是一次请求的过程。看到异常就知道这个接口可以处理认证异常(但这并不意味着这个接口必须在异常的情况调用)。看到接口方法没有返回值，说明参数里面有一个做了输出这样的工作。"
>
> 小黑: "通过这个方法的注释可以看出在调用这个方法之前会填充一个kv的存在。其中`key`是这个`AbstractAuthenticationProcessingFilter.SPRING_SECURITY_SAVED_REQUEST_KEY`, v暂时不知道"
>
> 小白: "你这也太官方话了吧，有没有人话版本的？"
>
> 小黑: "好吧. 这个接口将会在用户认完毕的时候调用。在这个接口中可能会存在一个结果，比如认证成功，又比如认证失败, 但最终要输出一个结果给用户"

```java
httpSecurity.exceptionHandling()
      .authenticationEntryPoint(new MyAuthenticationEntryPoint())
```

> 小黑: "别看这个接口的使用方法好像是在出现异常的时候调用，但是实际调用过程中，不管成功还是失败都会给调用到。"



### AbstractAuthenticationProcessingFilter



> 小黑: "这个类决定了我们的认证结果。如果成功，我们就返回成功。如果失败，就返回失败。但是密码比较的过程并不是在这个类中。而且在这个类的子类一下。"



![abstractauthenticationprocessingfilter](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202241490.png)





![image-20221220134627487](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212202239508.png)



> 小黑: "比如这个类的其中一个子类`UsernamePasswordAuthenticationFilter`, 这个过滤器只要获得的请求中的用户名和密码, 并创建了一个叫`UsernamePasswordAuthenticationToken`的对象。"
>
> 小黑: "并且在这个类的最后会调用认证方法`ProviderManager#authenticate`, 接着就会找到符合的`Provider`认证器`DaoAuthenticationProvider`"
>
> 小黑: "但他但是他不会真的去调用上面这个认证器，他会进去调用抽象类认证器`AbstractUserDetailsAuthenticationProvider#authenticate`"
>
> 小黑: "在这个方法中，它可以先去调用`retrieveUser`这个方法去数据库中获取用户名和密码, 而获取数据库的方法是这个接口`UserDetailsService`, 用户可以自定义实现这个接口。这样你就可以决定你的用户名和密码是从数据库中拿到还是内存中拿到。"
>
> 小黑: "请求中获取的用户名和方法和内存中获取的用户名方法在`additionalAuthenticationChecks`进行比较。底层最终还是直接使用`PasswordEncoder`比较密码"
>
> 小黑: "至此，主要的认证过程就结束了。剩下的就是保存一些东西。比如: `SecurityContextHolder`, `RememberMe`"

