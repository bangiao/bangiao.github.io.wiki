---
title: "014SpringCloud系列——SpringSecurity学习(七)"
date: 2022-11-21 09:50:50
categories: "springcloud"
tags: 
    - SpringSecurity
    - 认证
    - 登录
    - 角色
    - 源码分析
    - 过滤器
    - JPA
    - mybatis
    - 图片验证码
    - 多数据源
theme: nico
---
# `SpringSecurity`架构



官方用几张图片就较为简单的显示了`SpringSecurity`的架构



## 第一张图

![image-20221121064439555](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211210644201.png)

开篇第一句话 "`SpringSecurity`支持基于`Servlet Filters`"

第二句话解释了上图图示

The client sends a request to the application, and the container creates a `FilterChain` which contains the `Filter`s and `Servlet` that should process the `HttpServletRequest` based on the path of the request URI.



需要关注的是 `based on the path of the request URI` **过滤器根据 request URI路径 拦截**



除此之外他也说了除`DispatcherServlet`外的其他过滤器的功能:

- 要么切断`Filter Chain`(过滤器链), 通常这样的`Filter`会把执行的结果写入`HttpServletResponse`
- 要么修改准备传递给下游`Filter`的`HttpServletRequest`或者`HttpServletResponse`



然后给出了一个`FilterChain`工作的源码:

```java
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) {
	// do something before the rest of the application
    chain.doFilter(request, response); // invoke the rest of the application
    // do something after the rest of the application
}
```

对的, 就是 `doFilter`, 相当于 `nextFilter`



最后强调了 **Filter 之间的 顺序很重要** 这点记住了, 要考



## 第二张图



![image-20221121070407474](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211210704550.png)



可以看出来`DelegatingFilterProxy` 包装了一个 `Bean Filter`, 这个 `Bean Filter`是 `Spring Bean`获取出来的过滤器

这张图片主要强调 `DelegatingFilterProxy` , 一个在 `servlet` 和 `Spring` 之间牵线搭桥的家伙, 他的本质还是一个`Filter`过滤器

![image-20221121133613411](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211336508.png)



脱离官方文档, 我们来仔细看看这个过滤器



### 初始化过程



![image-20221121131225282](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211322819.png)



从上面那张图中可以瞄准如下图所示的函数

![image-20221121133202331](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211332455.png)



从`SpringMVC`上下文中获取 `Filter` 

> 这不就刚好诠释了`DelegatingFilterProxy`的作用么?



再跟

![image-20221121133511163](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211335272.png)

不是刚好配合上了么?



我们查找过滤器接口函数`init`

![image-20221121132551324](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211325430.png)

可以看到这个函数

```java
@Override
public final void init(FilterConfig filterConfig) throws ServletException {
   // 这个函数调用的是
   initFilterBean();
}
```



![image-20221121132908140](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211329227.png)



```java
@Override
protected void initFilterBean() throws ServletException {
   synchronized (this.delegateMonitor) {
      if (this.delegate == null) {
         if (this.targetBeanName == null) {
            this.targetBeanName = getFilterName();
         }
         // 直接获取 SpringMVC 的上下文
         WebApplicationContext wac = findWebApplicationContext();
         if (wac != null) {
            // 将获取到的 Filter 存储在delegate
            this.delegate = initDelegate(wac);
         }
      }
   }
}
```

中的

```java
// 根据targetBeanName从上下文中获取 Filter 过滤器
protected Filter initDelegate(WebApplicationContext wac) throws ServletException {
   // 获取 spring 容器中的 targetBeanName
   String targetBeanName = getTargetBeanName();
   // 从SpringMVC中获取Filter
   Filter delegate = wac.getBean(targetBeanName, Filter.class);
   if (isTargetFilterLifecycle()) {
      delegate.init(getFilterConfig());
   }
   // 返回 Filter
   return delegate;
}
```

`targetBeanName`属性的值哪来的? 看下图



![image-20221121132040517](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211320589.png)

他有4个构造函数, 其中第三个构造类我找到了 Example 代码

![image-20221121132201135](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211322214.png)

一看就知道是 `Shiro` 框架配置的`filter`

```java
public DelegatingFilterProxy(String targetBeanName) {
   this(targetBeanName, null);
}
```

![image-20221121134528522](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211345602.png)



### 调用Filter的过程



```java
@Override
public void doFilter(ServletRequest request, ServletResponse response, FilterChain filterChain)
      throws ServletException, IOException {

   // 如果需要, 可以懒加载初始化 delegate
   Filter delegateToUse = this.delegate;
   if (delegateToUse == null) {
      synchronized (this.delegateMonitor) {
         delegateToUse = this.delegate;
         if (delegateToUse == null) {
            WebApplicationContext wac = findWebApplicationContext();
            if (wac == null) {
               throw new IllegalStateException("No WebApplicationContext found: " +
                     "no ContextLoaderListener or DispatcherServlet registered?");
            }
            delegateToUse = initDelegate(wac);
         }
         this.delegate = delegateToUse;
      }
   }

   // 走我们获得的 DelegatingFilterProxy 的 doFilter
   invokeDelegate(delegateToUse, request, response, filterChain);
}
```



```java
protected void invokeDelegate(
      Filter delegate, ServletRequest request, ServletResponse response, FilterChain filterChain)
      throws ServletException, IOException {
   delegate.doFilter(request, response, filterChain);
}
```



### 其他



`DelegatingFilterProxy`的另一个好处就是允许延迟查找`Filter Bean`实例

这是非常重要的, 因为在容器启动之前, 容器需要注册`Filter`实例. 然而, `Spring`通常使用`ContextLoaderListener`去加载没有完成的`Spring Beans`, 直到注册了需要的`Filter`实例之后.



## 第三张图



![image-20221121142744068](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211427142.png)



在`FilterChainProxy`中包含`Spring Security`的`servlet`支持.

`FilterChainProxy`是一个`SpringSecurity`提供的特殊`Filter`, `FilterChainProxy`允许通过`SecurityFilterChain`委托给多个`Filter`实例. 因为`FilterChainProxy`是一个Bean对象, 它通常被包装在`DelegatingFilterProxy`中



## 第四张图



![image-20221121144257631](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211442719.png)



通过`FilterChainProxy` 使用`SecurityFilterChain` 以明确为此`request`调用哪些`Spring Security Filters`



> 意思就是`SecurityFilterChain`相当于`Filter`数组咯?



在 `SecurityFilterChain`中的`Security Filters`通常是一个`Beans`, 但他们被注册在`FilterChainProxy`而不是`DelegatingFilterProxy.`

`FilterChainProxy`提供了一堆比较好的方式以直接注册到`Servlet`容器或者`DelegatingFilterProxy`

首先, `FilterChainProxy`为所有 `Spring Security` 的 `Servlet` 支持提供了一个起点, 因为这个原因, 如果你正在尝试检修`Spring Security’s Servlet`支持, 在`FilterChainProxy`中添加一个调试点是非常好的开启方式.



此外, 当调用`SecurityFilterChain` 时, `FilterChainProxy`明确的提供了更多灵活的操作.

在`servlet`容器中, 只根据`URL`调用过滤器, 然而`FilterChainProxy`可以通过利用`RequestMatcher`接口在`HttpServletRequest`中根据任何方式确定调用关系



事实上, `FilterChainProxy` 可以被用于确定使用哪一个`SecurityFilterChain`. 这允许为你的引用的不同片段提供完全隔离的配置.



## 第五张图



![image-20221121165232890](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211652993.png)



在多个`SecurityFilterChain`块中, `FilterChainProxy`决定使用哪一个`SecurityFilterChain`.

只有第一次匹配的`SecurityFilterChain`将比调用. 如果请求了`/api/messages/`的URL, 那么它将会匹配`SecurityFilterChain0`的`/api/**`, 所以即便它匹配了`SecurityFilterChainn`, 也只会调用`SecurityFilterChain0`

如果`/message/`的URL被请求, 他将不会匹配`SecurityFilterChain0`的`/api/**`, 所以`FilterChainProxy`将会继续查找每一个`SecurityFilterChain`.

假设匹配的过程中没有符合的`SecurityFilterChain`, 将会匹配`/**`也就是`SecurityFilterChainn`



注意, `SecurityFilterChain0`只有三个`security`过滤器对象被配置, 然而`SecurityFilterChainn`有四个`security`过滤器被配置.

![image-20221121171324744](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211713843.png)



重要的是要注意，每个 `SecurityFilterChain` 都可以是唯一的并且是隔离配置的。事实上，如果应用程序希望 `Spring Security` 忽略某些请求，则 `SecurityFilterChain` 可能具有零个安全过滤器



## `SpringSecurity`异常处理



`ExceptionTranslationFilter`允许将`AccessDeniedException`和`AuthenticationException`写入到HTTP 响应

`ExceptionTranslationFilter`被插入到`FilterChainProxy`作为`Security Filters`的一部分



![image-20221121174603578](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211211746679.png)



- 首先, `ExceptionTranslationFilter`调用了`FilterChain.doFilter(request, response)`去调用应用的`restful`

- 如果没有认证用户, 或者它抛出了`AuthenticationException`则开始认证
  - 如果`SecurityContextHolder`被清空
  - 在`RequestCache`保存了`HttpServletRequest`, 当用户认证成功, `RequestCache`被用于去回复源请求
  - `AuthenticationEntryPoint`被用于从客户端请求凭据, 例如它可能重定向到登录页面, 或者发送`WWW-Authenticate header`

- 另外, 如果它有`AccessDeniedException`, 则访问拒绝. 调用`AccessDeniedHandler`去处理访问拒绝



> 如果应用程序未抛出`AccessDeniedException` 或者 `AuthenticationException`, 则`ExceptionTranslationFilter`不会做任何事情