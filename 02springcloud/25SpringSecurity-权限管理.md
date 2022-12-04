---
title: "25SpringSecurity-权限管理"
date: 2022-11-29 00:00:25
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


# 基于URL地址的权限管理

基于URL地址的权限管理主要是通过过滤器`FilterSecurityInterceptor` 来实现的。如果开发者配置了基于URL地址的权限管理，那么`FilterSecurityInterceptor`就会被自动添加到 `SpringSecurity`过滤器链中，在过滤器链中拦截下请求，然后分析当前用户是否具备请求所需要的权限，如果不具备，则抛出异常。
`FilterSecurityInterceptor`将请求拦截下来之后，会交给`AccessDecisionManager`进行处理，`AccessDecisionManager` 则会调用投票器进行投票，然后对投票结果进行决策，最终决定请求是否通过。



## 实战



### 基本用法



```java
@RestController
@Slf4j
public class IndexController {
   
   @GetMapping("admin")
   public String  admin() {
      return "hello admin";
   }
   
   @GetMapping("admin/get")
   public String adminGet(Long id) {
      return id + "\t admin get";
   }
   
   @GetMapping("user")
   public String user() {
      return "hello user";
   }
   
   @GetMapping("user/get")
   public String userGet(Long id) {
      return id + "\t user get";
   }
   
   @GetMapping("getInfo")
   public String getInfo(Long infoId) {
      return infoId + "\t getInfo";
   }
   
}
```



```java
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
   
   @Override
   protected void configure(AuthenticationManagerBuilder auth) throws Exception {
      auth.inMemoryAuthentication()
            .withUser("zhazha")
            .password("{noop}123456")
            .roles("admin")
            .and()
            .withUser("haha")
            .password("{noop}112233")
            .roles("user")
            .and()
            .withUser("xixi")
            .password("{noop}123")
            .authorities("READ_NODE");
   }
   
   @Override
   protected void configure(HttpSecurity http) throws Exception {
      http
            .authorizeRequests()
            .antMatchers("/admin/**").hasRole("admin")
            .antMatchers("/user/**").access("hasAnyRole('admin', 'user')")
            .antMatchers("/getInfo").hasAuthority("READ_NODE")
            .anyRequest().access("isAuthenticated()")
            .and().formLogin()
            .and().csrf().disable();
   }
}
```



### 角色继承



```java
@Bean
public RoleHierarchy roleHierarchy() {
   RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
   // 这里记得一定要加上角色的前缀, 因为前缀是大写, 所以角色名字通常也应该是大写
   // 不然就像下面那样, 尴尬, 这里做一个方面教材
   roleHierarchy.setHierarchy("ROLE_admin > ROLE_user");
   return roleHierarchy;
}
```



```java
@Override
protected void configure(AuthenticationManagerBuilder auth) throws Exception {
   auth.inMemoryAuthentication()
         .withUser("zhazha")
         .password("{noop}123456")
         .roles("admin")
         .and()
         .withUser("haha")
         .password("{noop}112233")
         .roles("user")
         .and()
         .withUser("xixi")
         .password("{noop}123")
         .authorities("READ_NODE");
}
```



```java
    @Override
   protected void configure(HttpSecurity http) throws Exception {
      http
            .authorizeRequests()
            .antMatchers("/admin/**").hasRole("admin")
//          .antMatchers("/user/**").access("hasAnyRole('admin', 'user')") // 使用了角色继承之后, 这个就不需要了
            .antMatchers("/user/**").access("hasAnyRole('user')")
            .antMatchers("/getInfo").hasAuthority("READ_NODE")
            .anyRequest().access("isAuthenticated()")
            .and().formLogin()
            .and().csrf().disable();
   }
```



#### 源码分析



这段源码分析是必须的, 晚上一堆配置方法, 但对于角色继承方法来说, 是有新旧方法之分的, 所以我们需要事先声明, 我们的版本是基于 Spring Boot 2.7.1

```java
@Bean
public RoleHierarchy roleHierarchy() {
   RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
   roleHierarchy.setHierarchy("ROLE_ADMIN > ROLE_USER > ROLE_GUEST");
   return roleHierarchy;
}
```



我们基于这段代码分析源码



首先我们进入的函数是这个:

```java
public void setHierarchy(String roleHierarchyStringRepresentation) {
   // 保存 ROLE_ADMIN > ROLE_USER > ROLE_GUEST
   this.roleHierarchyStringRepresentation = roleHierarchyStringRepresentation;
   buildRolesReachableInOneStepMap();
   buildRolesReachableInOneOrMoreStepsMap();
}
```



然后分为这两个方法`buildRolesReachableInOneStepMap` `buildRolesReachableInOneOrMoreStepsMap`



##### `buildRolesReachableInOneStepMap` 



```java
private void buildRolesReachableInOneStepMap() {
   this.rolesReachableInOneStepMap = new HashMap<>();
   // 首先对字符串进行 \n 分组, 然后遍历, 我们的代码少了 \n ROLE_ADMIN > ROLE_USER > ROLE_GUEST 
   for (String line : this.roleHierarchyStringRepresentation.split("\n")) {
      // 对 ' > '(大括号前面有空格, 至少一个空格) 进行分组
      String[] roles = line.trim().split("\\s+>\\s+");
      // i = 1, 只对前面两个角色有处理
      for (int i = 1; i < roles.length; i++) {
         // 拿出第一个 ROLE_ADMIN 虽然 i = 1 但是拿的是第 0 个
         String higherRole = roles[i - 1];
         // 拿到下一个角色, ROLE_USER 
         GrantedAuthority lowerRole = new SimpleGrantedAuthority(roles[i]);
         Set<GrantedAuthority> rolesReachableInOneStepSet;
         // 不包含 ROLE_ADMIN
         if (!this.rolesReachableInOneStepMap.containsKey(higherRole)) {
            rolesReachableInOneStepSet = new HashSet<>();
            // 以 ROLE_ADMIN 为 key, new 出 value
            this.rolesReachableInOneStepMap.put(higherRole, rolesReachableInOneStepSet);
         }
         else {
            rolesReachableInOneStepSet = this.rolesReachableInOneStepMap.get(higherRole);
         }
         // 将 ROLE_USER 添加到 ROLE_ADMIN 分组底下
         rolesReachableInOneStepSet.add(lowerRole);
      }
   }
}
```



上面的代码, 针对 `ROLE_ADMIN` 的分组, 添加了 `ROLE_USER`

然后在内部的那个 `for` 循环中, 对 `ROLE_USER` 创建了一个分组, 然后在 分组中添加 `ROLE_GUEST`



最终结果是

`ROLE_ADMIN` 分组只有 `ROLE_USER` 的权限

`ROLE_USER` 分组有 `ROLE_GUEST`权限



所以这么写, 最后的结果 原本 应该拥有 `ROLE_USER` 和 `ROLE_GUEST` 权限的 `ROLE_ADMIN` 只能有 `ROLE_USER` , 没有`ROLE_GUEST`的权限



> 如果我们没看`roleHierarchy.getReachableGrantedAuthorities`方法的话, 这肯定是不对的



> 这里其实三种方法都行
>
> ```java
> @Test
> public void test03() throws Exception {
>    RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
>    StrJoiner joiner = StrJoiner.of("\n").append("ROLE_ADMIN > ROLE_USER").append("ROLE_USER > ROLE_GUEST").append("ROLE_ADMIN > ROLE_GUEST");
>    roleHierarchy.setHierarchy(joiner.toString());
>    Collection<GrantedAuthority> authorityCollection = roleHierarchy.getReachableGrantedAuthorities(List.of(() -> "ROLE_ADMIN"));
>    for (GrantedAuthority grantedAuthority : authorityCollection) {
>       System.out.print(grantedAuthority.getAuthority() + "\t"); // ROLE_USER ROLE_GUEST ROLE_ADMIN
>    }
> }
> 
> @Test
> public void test02() throws Exception {
>    RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
>    roleHierarchy.setHierarchy("ROLE_ADMIN > ROLE_USER > ROLE_GUEST");
>    Collection<GrantedAuthority> authorityCollection = roleHierarchy.getReachableGrantedAuthorities(List.of(() -> "ROLE_ADMIN"));
>    for (GrantedAuthority grantedAuthority : authorityCollection) {
>       System.out.print(grantedAuthority.getAuthority() + "\t"); // ROLE_USER ROLE_GUEST ROLE_ADMIN
>    }
> }
> 
> @Test
> void test01() throws Exception {
>    RoleHierarchyImpl roleHierarchy = new RoleHierarchyImpl();
>    StringJoiner stringJoiner = new StringJoiner("\n");
>    stringJoiner.add("ROLE_ADMIN > ROLE_USER");
>    stringJoiner.add("ROLE_USER > ROLE_GUEST");
>    roleHierarchy.setHierarchy(stringJoiner.toString());
>    Collection<GrantedAuthority> authorityCollection = roleHierarchy.getReachableGrantedAuthorities(List.of(() -> "ROLE_ADMIN"));
>    for (GrantedAuthority grantedAuthority : authorityCollection) {
>       System.out.print(grantedAuthority.getAuthority() + "\t"); // ROLE_USER ROLE_GUEST ROLE_ADMIN
>    }
> }
> ```



##### `buildRolesReachableInOneOrMoreStepsMap`



给可达的分组继续添加剩余的角色



> 我们分析源码的过程完全按照`"ROLE_ADMIN > ROLE_USER > ROLE_GUEST"`分析的



```java
private void buildRolesReachableInOneOrMoreStepsMap() {
   this.rolesReachableInOneOrMoreStepsMap = new HashMap<>();
   // 迭代分组
   for (String roleName : this.rolesReachableInOneStepMap.keySet()) {
      // 拿出第一个分组下的成员列表
      Set<GrantedAuthority> rolesToVisitSet = new HashSet<>(this.rolesReachableInOneStepMap.get(roleName));
      // 
      Set<GrantedAuthority> visitedRolesSet = new HashSet<>();
      while (!rolesToVisitSet.isEmpty()) {
         // 拿到成员的第一个角色名
         GrantedAuthority lowerRole = rolesToVisitSet.iterator().next();
         // 把拿到的分组删除掉
         rolesToVisitSet.remove(lowerRole);
         // 将拿到的成员添加到 visitedRolesSet 集合中, 添加成功, 继续下一次循环
         // 核心代码在!this.rolesReachableInOneStepMap.containsKey(lowerRole.getAuthority())
         // 如果添加的 ROLE_ADMIN 组长的成员 ROLE_USER 在原先分组中也担任组长的话, 那意味着 ROLE_USER 组长底下的所有成员也是 ROLE_ADMIN 的成员
         // 因为 ROLE_ADMIN 也是 ROLE_USER 的成员
         // 所以下面的那个 !containsKey(不包含) 方法, 不执行
         if (!visitedRolesSet.add(lowerRole)
               || !this.rolesReachableInOneStepMap.containsKey(lowerRole.getAuthority())) {
            continue; // Already visited role or role with missing hierarchy
         }
         else if (roleName.equals(lowerRole.getAuthority())) {
            throw new CycleInRoleHierarchyException();
         }
        // 将搜索到的所有可达成员, 添加到新的集合的分组中, 换句话说就是new了个新的分组, 在分组 ROLE_USER 下, 添加可达成员 ROLE_GUEST
         // 如果是 ROLE_ADMIN 分组组长, 那么就添加 ROLE_USER 和 ROLE_GUEST
         // !containsKey 不包含代码不执行 continue 之后, 就会将 ROLE_USER 底下的所有成员都给 ROLE_ADMIN
         // 往这个集合 rolesToVisitSet 添加另一个集合后, 上面的 !rolesToVisitSet.isEmpty() 条件也满足了, 继续添加 ROLE_USER 的成员
         rolesToVisitSet.addAll(this.rolesReachableInOneStepMap.get(lowerRole.getAuthority()));
      }
      // 将上面的结果visitedRolesSet 添加到 roleName 的分组中
      this.rolesReachableInOneOrMoreStepsMap.put(roleName, visitedRolesSet);
   }

}
```

最终添加的结果是这样:

![image-20221202162341432](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212021623518.png)



至此分组彻底完成

##### `roleHierarchy.getReachableGrantedAuthorities`

```java
@Override
public Collection<GrantedAuthority> getReachableGrantedAuthorities(
      Collection<? extends GrantedAuthority> authorities) {
   if (authorities == null || authorities.isEmpty()) {
      return AuthorityUtils.NO_AUTHORITIES;
   }
   Set<GrantedAuthority> reachableRoles = new HashSet<>();
   // 从参数拿到的角色名被存入到下面的函数 ROLE_ADMIN
   Set<String> processedNames = new HashSet<>();
   for (GrantedAuthority authority : authorities) {
      // Do not process authorities without string representation
      if (authority.getAuthority() == null) {
         reachableRoles.add(authority);
         continue;
      }
      // processedNames.add("ROLE_ADMIN")
      if (!processedNames.add(authority.getAuthority())) {
         continue;
      }
      // Add original authority
      reachableRoles.add(authority);
      // 从这里拿到可达集合, 根据数组 ROLE_ADMIN 拿到组长的成员 ROLE_USER 和 ROLE_GUEST
      Set<GrantedAuthority> lowerRoles = this.rolesReachableInOneOrMoreStepsMap.get(authority.getAuthority());
      if (lowerRoles == null) {
         continue; // No hierarchy for the role
      }
      for (GrantedAuthority role : lowerRoles) {
         // 添加已经添加了 (ROLE_ADMIN) , 现在准备添加 ROLE_USER 和 ROLE_GUEST
         if (processedNames.add(role.getAuthority())) {
            // 将对象也添加到可达列表中(ROLE_ADMIN, ROLE_USER 和 ROLE_GUEST)
            reachableRoles.add(role);
         }
      }
   }
   return new ArrayList<>(reachableRoles);
}
```



最后结果: 

![image-20221202163159109](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212021631207.png)

结果返回到这样了:

![image-20221202163239489](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212021632571.png)



至此源码分析完成



总结下:

整个过程, 像是借助我们的表达式, 解析出我们写入的字符串的表达式, 存放在 `Map<String, Set<GrantedAuthority>> rolesReachableInOneStepMap`对象

但该集合中的内容是不完整的, `rolesReachableInOneStepMap`集合只能存放一级角色关系, 比如你是 `admin` , 那么该集合只能存放到 `user` 这个级别, 不能存放 `guest` 这个级别

接着就是搜索可达角色, 存放在这个集合中`Map<String, Set<GrantedAuthority>> rolesReachableInOneOrMoreStepsMap`

可达搜索的关键在于 `!this.rolesReachableInOneStepMap.containsKey(lowerRole.getAuthority())`判断. 如果该返回为 `true`, 则直接 `continue`, 返回 `false` 的话直接到`this.rolesReachableInOneOrMoreStepsMap.put(roleName, visitedRolesSet);`

> 上面的整个过程也非常简单, 如果 `ROLE_ADMIN` 的成员有一个 `ROLE_USER`, 然后在`rolesReachableInOneStepMap`分组中判断下 `ROLE_USER` 是否为组长, 如果是组长, 则意味着 `ROLE_ADMIN` 是`ROLE_USER` 的组长, 所以 `ROLE_USER` 的成员都是 `ROLE_ADMIN` 的

### 自定义表达式

```java
@Component
public class PermissionExpression {

   public boolean checkId(Authentication authentication, Long id) {
      if (authentication.isAuthenticated()) {
         return id % 2 == 0;
      }
      return false;
   }


   public boolean check(HttpServletRequest request1122) {
//    public boolean check(HttpServletRequest request) {
      // 这里的 username 字符串是不行的, username 参数可能随时更新
//    return "haha".equals(request.getParameter("username"));
      // 我们可以从下面的 ThreadLocal 里拿
      User user = (User) SecurityContextHolder.getContext().getAuthentication().getPrincipal();
      return "haha".equals(user.getUsername());
   }

}
```



```java
@Configuration
public class CustomSecurityConfig {
   
   @Bean
   public InMemoryUserDetailsManager userDetailsManager() {
      InMemoryUserDetailsManager userDetailsManager = new InMemoryUserDetailsManager();
      userDetailsManager.createUser(
            User
                  .withUsername("zhazha")
                  .password("{noop}123456")
                  .roles("ADMIN")
                  .build()
      );
      userDetailsManager.createUser(
            User.withUsername("haha")
                  .password("{noop}112233")
                  .roles("USER")
                  .build()
      );
      userDetailsManager.createUser(
            User.withUsername("xixi")
                  .password("{noop}123")
                  .authorities("node")
                  .build()
      );
      return userDetailsManager;
   }
   
   @Bean
   public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
      return httpSecurity.authorizeRequests()
            .antMatchers("/admin/{userId}")
            .access("@permissionExpression.checkId(authentication, #userId)")
            .antMatchers("/user")
            .access("isAuthenticated() and @permissionExpression.check(request)")
            .and().formLogin().and().csrf().disable().build();
   }
   
}
```



```java
@GetMapping("admin/{userId}")
public String get(@PathVariable("userId") Long userId) {
   return userId + "\t path admin get";
}

@GetMapping("user")
public String user() {
   return "hello user";
}
```



## 源码分析



用户通过浏览器发送URL地址，由`FilterSecurityInterceptor`判断是否具有相应的访问权限。

对于用户请求的方法权限，例如注解`@PreAuthorize("hasRole('ADMIN')")`，由`MethodSecurityInterceptor`判断

两个拦截器都继承了`AbstractSecurityInterceptor`



我们分析 `AbstractSecurityInterceptor`, 发现他有三个核心函数

- `beforeInvocation`: 前置处理器
- `finallyInvocation`: 后置处理器
- `afterInvocation`: 收尾工作



![image-20221201161714310](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212011617136.png)

`FilterSecurityInterceptor`的核心代码:



```java
public void invoke(FilterInvocation filterInvocation) throws IOException, ServletException {
   // 忽略代码上面代码
   // 调用 AbstractSecurityInterceptor的第一个核心代码, 前置处理器
   InterceptorStatusToken token = super.beforeInvocation(filterInvocation);
   try {
      filterInvocation.getChain().doFilter(filterInvocation.getRequest(), filterInvocation.getResponse());
   }
   finally {
      super.finallyInvocation(token);
   }
   super.afterInvocation(token, null);
}
```



看上面的核心代码, 我们可以把分析过程分为三个部分:

- 前置
- 后置
- 清除



### 前置



源码分析一张图:

![前置处理器源码分析](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212011900238.png)



1. 找匹配器
   1. ![image-20221201190155219](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212011901297.png)
2. 匹配器跟 `request` 做匹配, 找到匹配器对应 `access` 的决策器
3. 拿到对应的投票器
4. 投票器拿到我们自定义的权限表达式
5. 自定义表达式执行代码, 根据返回值判断是否有权限访问





## 动态管理权限规则



> ###### 注意使用动态管理规则后, 角色继承将会失效, 因为你只需要修改表结构就可以达到修改角色和权限之间的关系



动态管理权限规则就是我们将URL拦截规则和访问URL所需要的权限都保存在数据库中，这样，在不改变源代码的情况下，只需要修改数据库中的数据，就可以对权限进行调整。



### 数据库设计



![image-20221201194729794](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212011948312.png)



![image-20221201202247473](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212012022629.png)

![image-20221201204456819](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212012044899.png)

![image-20221201204514764](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212012045821.png)

![image-20221201210323146](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212012103209.png)



![image-20221202214744019](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212022147135.png)



> 这里的Menu相当于资源



### 核心代码

```java
@Component
@Setter
public class CustomSecurityMetaSource implements FilterInvocationSecurityMetadataSource {
   
   @Resource
   private MenuService menuService;
   
   private final AntPathMatcher antPathMatcher = new AntPathMatcher();
   
   /**
    * @param object 该参数是受保护对象, 如果是基于 URL , 那么受保护对象就是 FilterInvocation
    * @return 受保护对象所需的权限
    * @throws IllegalArgumentException
    */
   @Override
   public Collection<ConfigAttribute> getAttributes(Object object) throws IllegalArgumentException {
      // 提取当前URL地址
      String requestURI = ((FilterInvocation) object).getRequest().getRequestURI();
      // 拿到所有菜单, 该菜单里有匹配规则 pattern
      List<Menu> allMenu = menuService.getAllMenu();
      // 做匹配
      for (Menu menu : allMenu) {
         if (antPathMatcher.match(menu.getPattern(), requestURI)) {
            // 匹配成功, 拿到 role 列表, 也就是我们的权限
            if (menu.getRoleList() == null || menu.getRoleList().isEmpty()) {
               continue;
            }
            String[] roles = menu.getRoleList().stream().map(Role::getName).toArray(String[]::new);
            return SecurityConfig.createList(roles);
         }
      }
      // 都匹配不上, 返回 null
      // 需要修改 AbstractSecurityInterceptor 对象的 rejectPublicInvocations属性了, 默认为false , 表示当 getAttributes 返回 null时, 允许访问受保护对象
      return null;
   }
   
   // 用来返回所有的权限属性, 以便在项目启动阶段做校验, 如果不需要校验, 则直接返回 null 即可
   @Override
   public Collection<ConfigAttribute> getAllConfigAttributes() {
      return null;
   }
   
   // 表示当前对象支持处理的受保护对象是 FilterInvocation
   @Override
   public boolean supports(Class<?> clazz) {
      return FilterInvocation.class.isAssignableFrom(clazz);
   }
}
```



```java
public class UserService implements UserDetailsService {
	
	@Resource
	private UserMapper userMapper;
	
	@Resource
	private RoleMapper roleMapper;
	
	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		User user = userMapper.loadUserByUsername(username);
		if (null == user) {
			throw new UsernameNotFoundException("用户不存在");
		}
		user.setRoles(roleMapper.listRoleByUid(user.getId()));
		return user;
	}
}
```



```java
@Service
public class MenuService {
	
	@Resource
	private MenuMapper menuMapper;
	
	public List<Menu> getAllMenu() {
		return menuMapper.getAllMenu();
	}
	
}
```



`UserMapper`:

```java
@Select("select u.* from user u where u.enabled = true and u.locked = false and u.username = #{username}")
	User loadUserByUsername(@Param("username") String username);
```



`RoleMapper`:

```java
@Select("SELECT r.* FROM user_role AS ur \n" +
              "INNER JOIN role AS r ON ur.rid = r.id \n" +
              "WHERE ur.uid = #{uid}")
@ResultMap("BaseResultMap")
List<Role> listRoleByUid(@Param("uid") Long uid);
```



`MenuMapper`: 

```java
@Select("select m.*, r.*, r.id as rid from menu m " +
              " left join menu_role mr on mr.mid = m.id " +
              "left join role r on r.id = mr.rid ")
@ResultMap(value = "MenuAndRole")
List<Menu> getAllMenu();
```



```xml
<resultMap id="BaseResultMap" type="com.zhazha.dynamic.entity.Menu">
    <!--@mbg.generated-->
    <!--@Table menu-->
    <id column="id" jdbcType="BIGINT" property="id"/>
    <result column="pattern" jdbcType="VARCHAR" property="pattern"/>
</resultMap>
<resultMap id="MenuAndRole" type="com.zhazha.dynamic.entity.Menu" extends="BaseResultMap">
    <collection property="roleList" ofType="com.zhazha.dynamic.entity.Role" autoMapping="true">
        <id column="rid" property="id"/>
    </collection>
</resultMap>
```



完整代码可以去我的`gitee`, 找`Spring Security`分支的

 ![image-20221202214906047](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212022149179.png)

项目中找



由于`/hello`接口不包含在 **URL-权限** 映射关系中，所以任何用户都可以访问`/hello`接口，包括匿名用户。**如果希望所有的 URL地址都必须在数据库中配置URL-权限映射关系后才能访问**，那么可以通过如下配置实现:

```java
@Bean
public SecurityFilterChain securityWebFilterChain(HttpSecurity httpSecurity) throws Exception {
   ApplicationContext applicationContext = httpSecurity.getSharedObject(ApplicationContext.class);
   return httpSecurity
         .apply(new UrlAuthorizationConfigurer<>(applicationContext))
         .withObjectPostProcessor(new ObjectPostProcessor<FilterSecurityInterceptor>() {
            @Override
            public <O extends FilterSecurityInterceptor> O postProcess(O object) {
               object.setSecurityMetadataSource(customSecurityMetaSource);
               // 所有的url必须在数据库中存在, 才能够访问, 否则不行
               object.setRejectPublicInvocations(true);
               return object;
            }
         })
         .and()
       ...
         .build();
}
```



咱们现在可以写源码流程图了, 上次写的源码流程图写的是SpEL的流程, 这次改正常流程



![Spring Security授权过程(基于URL)](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212022320637.png)



总体思路是

1. 从 `request` 的 `url` 拿出所需要的权限, 这里我们自定义实现了这个过程, 从数据库中拿到匹配的权限

2. 拿出当前登录用户的权限, 这里我们也是从数据库中拿到数据, 也需要自定义实现

   1. > 主要目的是实现让我们的`User`对象`UserDetails`的`getAuthorities`方法, 所以我们设置进来的 roles 集合最终还是需要通过`getAuthorities`返回出去

3. 比较, 完事



# 基于方法的权限管理

基于方法的方式存在前置和后置处理方式

基本原理使用 `AOP` 实现, Spring Security中通过`MethodSecurityInterceptor`来提供相关实现



## 注解介绍



目前在Spring Boot中基于方法的权限管理主要是通过注解来实现，我们需要通过`@EnableGlobalMethodSecurity`注解开启权限注解的使用，用法如下:

```java
@Configuration
@EnableGlobalMethodSecurity(prePostEnabled = true, securedEnabled = true, jsr250Enabled = true)
public class SecurityConfig {
}
```



这个注解中我们设置了三个属性:

- `prePostEnabled`:开启Spring Security提供的四个权限注解，`@PostAuthorize`、`@PostFilter`、`@PreAuthorize` 以及`@PreFilter`，这四个注解支持权限表达式，功能比较丰富。
- `securedEnabled`:开启Spring Security提供的`@Secured`注解，该注解不支持权限表达式。
- `jsr250Enabled`:开启`JSR-250`提供的注解，主要包括`@DenyAll`、`@PermitAll`以及`@RolesAllowed`三个注解，这些注解也不支持权限表达式。



这些注解的含义分别如下:
`@PostAuthorize`:在目标方法执行之后进行权限校验。

`@PostFilter`:在目标方法执行之后对方法的返回结果进行过滤。

`@PreAuthorize`:在目标方法执行之前进行权限校验。

`@PreFilter`:在目标方法执行之前对方法参数进行过滤。

`@Secured`:访问目标方法必须具备相应的角色。

`@DenyAll`:拒绝所有访问。

`@PermitAll`:允许所有访问。

`@RolesAllowed`:访问目标方法必须具备相应的角色。



> 这些基于方法的权限管理相关的注解，一般来说只要设置`prePostEnabled=true`就够用了。



## 注解: 访问前判断权限



在调用函数前, 判断当前登录的用户是否满足条件



配置启动注解功能

```java
@Configuration
@EnableGlobalMethodSecurity(prePostEnabled = true, securedEnabled = true, jsr250Enabled = true)
public class SecurityConfig {
}
```



> `prePostEnabled = true`注解启动了下面三个注解
>
> ```sh
> `@PostAuthorize`、`@PostFilter`、`@PreAuthorize` 以及`@PreFilter`
> ```



```java
// 在访问前判断权限
@PreAuthorize("hasRole('ADMIN') and authentication.name == 'zhazha'")
public String hello() {
   return "hello";
}

@PreAuthorize("authentication.name == #name")
public String world(String name) {
   return "hello: " + name;
}
```



```java
@Resource
private HelloService helloService;

@WithMockUser(roles = "ADMIN", username = "zhazha")
@Test
void hello() {
   String s = helloService.hello();
   Assert.notNull(s);
   Assert.equals("hello", s);
}

@WithMockUser(username = "zhazha")
@Test
void world() {
   String s = helloService.world("zhazha");
   Assert.notNull(s);
   Assert.equals("hello: zhazha", s);
}
```



> `WithMockUser`需要导入依赖
>
> ```xml
> <dependency>
>     <groupId>org.springframework.security</groupId>
>     <artifactId>spring-security-test</artifactId>
> </dependency>
> ```



## 注解: 函数即将调用前过滤参数



函数调用前, 参数的过滤, 过滤后不满足条件的参数将被丢弃, 不再传递到函数中



```java
@PreFilter(filterTarget = "users", value = "filterObject.id % 2 != 0")
public void addUser(List<User> users, Integer other) {
   System.out.println("users = " + users);
}
```



```java
@Test
@WithMockUser(username = "zhazha")
void addUser() {
   ArrayList<User> users = new ArrayList<>();
   for (int i = 0; i < 10; i++) {
      users.add(new User(Integer.toUnsignedLong(i), "zhazha", "123456", true, false));
   }
   helloService.addUser(users, 99);
}
```



结果: 

```sh
users = [User(id=1, username=zhazha, password=123456, enabled=true, locked=false), User(id=3, username=zhazha, password=123456, enabled=true, locked=false), User(id=5, username=zhazha, password=123456, enabled=true, locked=false), User(id=7, username=zhazha, password=123456, enabled=true, locked=false), User(id=9, username=zhazha, password=123456, enabled=true, locked=false)]
```



## 注解: 函数调用后权限判断



在函数调用后, 再进行权限判断, 很少用, 主要针对ACL权限模式



```java
@PostAuthorize(value = "returnObject.password != null and @helloService.hello().equals('hello')")
public User getUserById(Long id, String passowrd) {
   return new User(id,"zhazha",passowrd, true, false);
}
```



> 这里还带着函数调用: `@helloService.hello().equals('hello')`



该注解主要处理点是返回值`returnObject`



```java
@WithMockUser(username = "zhazha", roles = "ADMIN")
@Test
void getUserById() {
   User user = helloService.getUserById(1L, "123456");
   System.out.println(user);
}
```



> 这种在函数调用之后判断权限的方式使用的比较少, 在ACL权限模式可能会用得到, 平时很少



## 注解: 函数返回值过滤



过滤函数返回值的内容, 不满足过滤条件的返回值将被丢弃, 剩下的值返回







