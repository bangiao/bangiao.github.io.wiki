---
title: "13SpringSecurity-将密码保存数据库"
date: 2022-11-18 09:50:50
categories: "springcloud"
tags: 
    - springsecurity
    - 认证
    - 登录
    - 角色
    - 源码分析
    - 过滤器
    - 源码分析
    - JPA
    - mybatis
    - 数据库
    - 加密
    - 密码
    - 加密方式
theme: nico
---



# SpringSecurity认证

## 用户数据保存到数据库



 Spring Security默认将用户的数据保存在内存中，但在实际开发中肯定是不可能保存在内存的，需要保存在数据库。



### 基于内存



前面案例中用户的定义本质上还是基于内存，只是我们没有将`InMemoryUserDetailsManager`类明确抽出来自定义，现在我们通过自定义`InMemoryUserDetailsManager`来看一下基于内存的用户是如何自定义的。
重写`WebSecurityConfigurerAdapter`类的`configure(AuthenticationManagerBuilder)`方法，内容如下:



```java
@Configuration
public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
	@Override
	protected void configure(AuthenticationManagerBuilder auth) throws Exception {
		InMemoryUserDetailsManager detailsManager = new InMemoryUserDetailsManager();
		detailsManager.createUser(User.withUsername("zhazha")
				.password("{noop}123456")
				.roles("admin")
				.build());
		detailsManager.createUser(User.withUsername("zhangsan")
				.password("{noop}666666")
				.roles("user")
				.build());
		auth.userDetailsService(detailsManager);
	}
}
```



但是`WebSecurityConfigurerAdapter`早就不推荐使用了

> 小白: "不推荐用了，你怎么还要用呢？"
>
> 小黑: "你认为企业会用最新版本吗？肯定不是。"

现在都是这么用:

```java
@Bean
public UserDetailsService inMemoryUserDetailsManager() {
    InMemoryUserDetailsManager userDetailsManager = new InMemoryUserDetailsManager();
    userDetailsManager.createUser(User.withUsername("zhazha")
                                  .password("{noop}123456")
                                  .roles("admin")
                                  .build());
    userDetailsManager.createUser(User.withUsername("zhangsan")
                                  .password("{noop}666666")
                                  .roles("user")
                                  .build());
    return userDetailsManager;
}
```



用户账户都被 `put` 到这个对象中(也就是内存中)

![image-20221115111214823](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151112897.png)

> 小白: "底层居然这么简单，就是一个`map`就这样完事了。"

这些代码都相当的简单, 就不深入研究了

![image-20221115111310877](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151113967.png)



需要仔细研究的是这个:

![image-20221115121426489](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151214564.png)



![image-20221115121605411](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151216526.png)



只要`Spring`容器中不存在

```java
AuthenticationManager.class, AuthenticationProvider.class, UserDetailsService.class, AuthenticationManagerResolver.class
```

这几个类的`Bean`, 那么这个自动配置类就开启, 下面的`InMemoryUserDetailsManager`

```java
@Bean
@Lazy
public InMemoryUserDetailsManager inMemoryUserDetailsManager(SecurityProperties properties, ObjectProvider<PasswordEncoder> passwordEncoder) {
   SecurityProperties.User user = properties.getUser();
   List<String> roles = user.getRoles();
   return new InMemoryUserDetailsManager(
         User.withUsername(user.getName()).password(getOrDeducePassword(user, passwordEncoder.getIfAvailable())).roles(StringUtils.toStringArray(roles)).build());
}
```

就会生效, 否则不生效



> 意味着我们自己实现一个Spring Bean 为 `AuthenticationManager.class, AuthenticationProvider.class, UserDetailsService.class, AuthenticationManagerResolver.class`这些对象的时候, 就需要给他一种`User`数据存储的对象
>
> ![image-20221115122146949](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151221020.png)
>
> 自定义实现
>
> ```java
> public interface UserDetailsService {
>    
>    	UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
> 
> }
> ```
>
> 内部使用`mybatis/JPA`根据`username`用户, 并将其加入到`Spring`容器内, `SpringSecurity`就会使用我们的`UserDetailsService`

### 基于`JDBCUserDetailsManager`



`JdbcUserDetailsManager`支持将用户数据持久化到数据库，同时它封装了一系列操作用户的方法，例如用户的添加、更新、查找等。

![image-20221115111448510](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151114602.png)



![image-20221115111521209](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151115284.png)



而表结构在这里![image-20221115112325406](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151123500.png)

另一方面，由于要将数据存入数据库中，所以我们的项目也要提供数据库支持，`JdbcUserDetailsManager`底层实际上是使用`JdbcTemplate` 来完成的

![image-20221115112551796](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211151125870.png)



需要引入这两个依赖

```java
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jdbc</artifactId>
</dependency>
```



在`application.yml`中填入:

```yaml
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/spring_security?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC
    username: root
    password: 123456
    type: com.zaxxer.hikari.HikariDataSource
```

执行刚刚的`user.ddl` sql语句, 创建表结构



这种方式虽然可以对数据库进行`curd`, 但是不太灵活

> 小白: "这种方式肯定是很少使用的。"

### 基于mybatis



![image-20221117210444814](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211172104935.png)

> 小黑: "这种表结构设计存在问题，企业中肯定是不会这么玩的，这里只是为了 quick start."

代码可以在这里抄:

```java
public class UserDetailsServiceAutoConfiguration {

	private static final String NOOP_PASSWORD_PREFIX = "{noop}";

	private static final Pattern PASSWORD_ALGORITHM_PATTERN = Pattern.compile("^\\{.+}.*$");

	private static final Log logger = LogFactory.getLog(UserDetailsServiceAutoConfiguration.class);

	@Bean
	@Lazy
	public InMemoryUserDetailsManager inMemoryUserDetailsManager(SecurityProperties properties,
			ObjectProvider<PasswordEncoder> passwordEncoder) {
		SecurityProperties.User user = properties.getUser();
		List<String> roles = user.getRoles();
		return new InMemoryUserDetailsManager(
				User.withUsername(user.getName()).password(getOrDeducePassword(user, passwordEncoder.getIfAvailable()))
						.roles(StringUtils.toStringArray(roles)).build());
	}
```

> 小白: "这段代码是从哪里找到的？"
>
> 小黑: "找到`SecurityAutoConfiguration`, 就可以找到更多相关自动配置类的。"

![image-20221220230032429](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202212251642241.png)

依赖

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
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jdbc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
    </dependency>
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>druid-spring-boot-starter</artifactId>
        <version>1.2.15</version>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>com.github.pagehelper</groupId>
        <artifactId>pagehelper-spring-boot-starter</artifactId>
        <version>1.4.5</version>
    </dependency>
</dependencies>
```



```yaml
server:
  port: 8080
spring:
  application:
    name: mybatis-spring-security
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: 123456
    url: jdbc:mysql://127.0.0.1:3306/spring_security?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC
    type: com.alibaba.druid.pool.DruidDataSource
mybatis:
  configuration:
    map-underscore-to-camel-case: true
  type-aliases-package: com.zhazha.springcloud.entity
  mapper-locations: classpath*:/mapper/**/*.xml

```





```java
@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class Roles implements Serializable {
    private Long id;

    private String role;

    private static final long serialVersionUID = 1L;
}

@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class SysUserRole implements Serializable {
    private Long userId;

    private Long roleId;

    private static final long serialVersionUID = 1L;
}

@Data
@Builder
@AllArgsConstructor
@NoArgsConstructor
public class Users implements Serializable, UserDetails {
    private Long id;

    private String username;

    private String password;

    private Boolean enabled;

    private Boolean accountnonexpired;

    private Boolean accountnonlocked;

    private Boolean credentialsnonexpired;

    private List<Roles> rolesList;

    private static final long serialVersionUID = 1L;

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        ArrayList<SimpleGrantedAuthority> authorities = new ArrayList<>();
        for (Roles roles : getRolesList()) {
            authorities.add(new SimpleGrantedAuthority(roles.getRole()));
        }
        return authorities;
    }

    @Override
    public boolean isAccountNonExpired() {
        return accountnonexpired;
    }

    @Override
    public boolean isAccountNonLocked() {
        return accountnonlocked;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return credentialsnonexpired;
    }

    @Override
    public boolean isEnabled() {
        return enabled;
    }
}
```



```java
@Mapper
public interface SysUserRoleMapper {
    /**
     * insert record to table
     * @param record the record
     * @return insert count
     */
    int insert(SysUserRole record);

    /**
     * insert record to table selective
     * @param record the record
     * @return insert count
     */
    int insertSelective(SysUserRole record);

    void insertBatch(@Param("sysUserRoleList") List<SysUserRole> sysUserRoleList);
}
```



```java
@Mapper
public interface UsersMapper {
    /**
     * delete by primary key
     * @param id primaryKey
     * @return deleteCount
     */
    int deleteByPrimaryKey(Long id);

    /**
     * insert record to table
     * @param record the record
     * @return insert count
     */
    int insert(Users record);

    /**
     * insert record to table selective
     * @param record the record
     * @return insert count
     */
    int insertSelective(Users record);

    /**
     * select by primary key
     * @param id primary key
     * @return object by primary key
     */
    Users selectByPrimaryKey(Long id);

    /**
     * update record selective
     * @param record the updated record
     * @return update count
     */
    int updateByPrimaryKeySelective(Users record);

    /**
     * update record
     * @param record the updated record
     * @return update count
     */
    int updateByPrimaryKey(Users record);

    @Select("select * from users")
    List<Users> findAll();

    @Select("select *, r.id rid from spring_security.users u " +
            "join sys_user_role sur on u.id = sur.user_id " +
            "join roles r on r.id = sur.role_id " +
            "where u.username = #{username} and u.enabled = true ")
    @ResultMap("UserJoinRole")
    Users loadUserByUsername(@Param("username") String username);
}
```



```java
@Mapper
public interface RolesMapper {
    /**
     * delete by primary key
     * @param id primaryKey
     * @return deleteCount
     */
    int deleteByPrimaryKey(Long id);

    /**
     * insert record to table
     * @param record the record
     * @return insert count
     */
    int insert(Roles record);

    /**
     * insert record to table selective
     * @param record the record
     * @return insert count
     */
    int insertSelective(Roles record);

    /**
     * select by primary key
     * @param id primary key
     * @return object by primary key
     */
    Roles selectByPrimaryKey(Long id);

    /**
     * update record selective
     * @param record the updated record
     * @return update count
     */
    int updateByPrimaryKeySelective(Roles record);

    /**
     * update record
     * @param record the updated record
     * @return update count
     */
    int updateByPrimaryKey(Roles record);

    @Select("select * from roles")
    List<Roles> findAll();
}
```





`UserMapper.xml`

```xml
<resultMap id="BaseResultMap" type="com.zhazha.springcloud.entity.Users">
    <!--@mbg.generated-->
    <!--@Table users-->
    <id column="id" jdbcType="BIGINT" property="id"/>
    <result column="username" jdbcType="VARCHAR" property="username"/>
    <result column="password" jdbcType="VARCHAR" property="password"/>
    <result column="enabled" jdbcType="BIT" property="enabled"/>
    <result column="accountNonExpired" jdbcType="BIT" property="accountnonexpired"/>
    <result column="accountNonLocked" jdbcType="BIT" property="accountnonlocked"/>
    <result column="credentialsNonExpired" jdbcType="BIT" property="credentialsnonexpired"/>
</resultMap>
<resultMap id="UserJoinRole" type="Users" extends="BaseResultMap">
    <collection property="rolesList" ofType="com.zhazha.springcloud.entity.Roles" autoMapping="true">
        <id column="rid" property="id"/>
    </collection>
</resultMap>
```

> 小黑: "这里的代码不需要人去写，我们只需要写部分`mapper`和`service`的代码就行了，其他代码都是自动生成的。"

其他`Mapper xml`就不贴了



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



```java
@Configuration
public class SecurityConfig {
	
	@Bean
	public UserDetailsService userDetailsService() {
		return new MybatisUserDetailsService();
	}
	
	@Bean
	public PasswordEncoder passwordEncoder() {
		return PasswordEncoderFactories.createDelegatingPasswordEncoder();
	}

	@Bean
	public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
		return httpSecurity.authorizeHttpRequests()
				.anyRequest().authenticated()
				.and()
				.formLogin()
				.defaultSuccessUrl("/hello", true)
				.permitAll()
				.and()
				.logout()
				.logoutUrl("/logout")
				.logoutSuccessUrl("/login")
				.clearAuthentication(true)
				.invalidateHttpSession(true)
				.and()
				.build();
	}
	
}

```



```java
@RestController
@Slf4j
public class HelloController {

	@GetMapping("hello")
	public HashMap<String, Object> hello(Authentication authentication) {
		HashMap<String, Object> map = new HashMap<>();
		Object credentials = authentication.getCredentials();
		Collection<? extends GrantedAuthority> authorities = authentication.getAuthorities();
		Object details = authentication.getDetails();
		Object principal = authentication.getPrincipal();
		String name = authentication.getName();
		map.put("credentials", credentials);
		map.put("authorities", authorities);
		map.put("details", details);
		map.put("principal", principal);
		map.put("name", name);
		return map;
	}
	
}
```



![image-20221117113023354](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211171135949.png)



![image-20221117113545608](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211171135684.png)



```java
@MapperScan(value = "com.zhazha.springcloud.mapper")
@SpringBootApplication
public class MybatisSpringSecurityApplication {
	
	public static void main(String[] args) throws Exception {
		SpringApplication.run(MybatisSpringSecurityApplication.class, args);
	}
	
}
```





### 基于JPA

![](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211172104307.png)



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
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jdbc</artifactId>
    </dependency>
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>druid-spring-boot-starter</artifactId>
        <version>1.2.15</version>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-jpa</artifactId>
        <version>5.0.0</version>
    </dependency>
    <dependency>
        <groupId>com.querydsl</groupId>
        <artifactId>querydsl-apt</artifactId>
        <version>5.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>com.mysema.maven</groupId>
            <artifactId>apt-maven-plugin</artifactId>
            <version>1.1.3</version>
            <executions>
                <execution>
                    <goals>
                        <goal>process</goal>
                    </goals>
                    <configuration>
                        <outputDirectory>target/generated-sources/java</outputDirectory>
                        <processor>com.querydsl.apt.jpa.JPAAnnotationProcessor</processor>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

> 小黑: `hibernate`比较麻烦，所以这里使用了JPA并且使用了`querydsl`"

```yaml
server:
  port: 8080
spring:
  application:
    name: jpa-spring-security
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    username: root
    password: 123456
    url: jdbc:mysql://127.0.0.1:3306/spring_security?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC
    type: com.alibaba.druid.pool.DruidDataSource
  jpa:
    database: mysql
    database-platform: org.hibernate.dialect.MySQL8Dialect
    hibernate:
      ddl-auto: none
      naming:
        physical-strategy: org.hibernate.boot.model.naming.PhysicalNamingStrategyStandardImpl
        implicit-strategy: org.hibernate.boot.model.naming.ImplicitNamingStrategyLegacyJpaImpl
    properties:
      hibernate:
        format_sql: true
        show_sql: true
    open-in-view: false
```



```java
@Configuration
public class SecurityConfig {

    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.registerModule(new Hibernate5Module());
        return objectMapper;
    }

    @Bean
    public SecurityUserDetails securityUserDetails() {
        return new SecurityUserDetails();
    }

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity httpSecurity) throws Exception {
        return httpSecurity
                .authorizeHttpRequests()
                .anyRequest()
                .authenticated()
                .and()
                .formLogin()
                .defaultSuccessUrl("/index")
                .permitAll()
                .and()
                .logout()
                .logoutSuccessUrl("/login")
                .clearAuthentication(true)
                .invalidateHttpSession(true)
                .and()
                .build();
    }

}

```



```java
@Builder
@AllArgsConstructor
@NoArgsConstructor
@Getter
@Setter
@ToString
@Entity
@Table(name = "roles", schema = "spring_security", indexes = {
        @Index(name = "unique_role", columnList = "role", unique = true)
})
public class Role {
    @Id
    @Column(name = "id", nullable = false)
    private Long id;

    @Column(name = "role")
    private String role;

    @ToString.Exclude
    @OneToMany(mappedBy = "role")
    private Set<SysUserRole> sysUserRoles = new LinkedHashSet<>();
}

@Builder
@AllArgsConstructor
@NoArgsConstructor
@Getter
@Setter
@ToString
@Entity
@Table(name = "users", schema = "spring_security")
@JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id")
public class User implements UserDetails {
    @Id
    @GeneratedValue(generator = "id")
    @GenericGenerator(name = "id", strategy = "com.zhazha.springcloud.utils.SnowIdGenerator")
    @Column(name = "id", nullable = false)
    private Long id;

    @Column(name = "username", nullable = false)
    private String username;

    @Column(name = "password")
    private String password;

    @Column(name = "enabled")
    private Boolean enabled;

    @Column(name = "accountNonExpired")
    private Boolean accountNonExpired;

    @Column(name = "accountNonLocked")
    private Boolean accountNonLocked;

    @Column(name = "credentialsNonExpired")
    private Boolean credentialsNonExpired;

    @ToString.Exclude
    @OneToMany(mappedBy = "user")
    private Set<SysUserRole> sysUserRoles = new LinkedHashSet<>();

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        ArrayList<SimpleGrantedAuthority> authorities = new ArrayList<>();
        for (SysUserRole sysUserRole : getSysUserRoles()) {
            Role role = sysUserRole.getRole();
            authorities.add(new SimpleGrantedAuthority(role.getRole()));
        }
        return authorities;
    }

    @Override
    public boolean isAccountNonExpired() {
        return accountNonExpired;
    }

    @Override
    public boolean isAccountNonLocked() {
        return accountNonLocked;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        return credentialsNonExpired;
    }

    @Override
    public boolean isEnabled() {
        return enabled;
    }
}

@Builder
@AllArgsConstructor
@NoArgsConstructor
@Getter
@Setter
@ToString
@Entity
@Table(name = "sys_user_role", schema = "spring_security")
public class SysUserRole {

    @Id
    @Column(name = "id", nullable = false)
    private Long id;

    @ToString.Exclude
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @ToString.Exclude
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "role_id", nullable = false)
    private Role role;

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || Hibernate.getClass(this) != Hibernate.getClass(o)) return false;
        SysUserRole that = (SysUserRole) o;
        return id != null && Objects.equals(id, that.id);
    }

    @Override
    public int hashCode() {
        return getClass().hashCode();
    }
}
```



```java
public interface RoleRepository extends JpaRepository<Role, Long> {
}

public interface SysUserRoleRepository extends JpaRepository<SysUserRole, Long> {
}

public interface UserRepository extends JpaRepository<User, Long> {
    @Query("select u from User u where u.username = :username and u.enabled = true ")
    User findByUsernameAndEnabled(@Param("username") String username);
}
```



```java
public class SecurityUserDetails implements UserDetailsService {

    @PersistenceContext
    private EntityManager entityManager;

    @Resource
    private UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
//        User user = queryDSLGetUser(username);
        User user = userRepository.findByUsernameAndEnabled(username);
        if (user == null) return null;
        // 加载懒加载的集合, 防止 session 在关闭之后无法读取到懒加载的集合
        Hibernate.initialize(user.getSysUserRoles());
        Set<SysUserRole> sysUserRoles = user.getSysUserRoles();
        for (SysUserRole sysUserRole : sysUserRoles) {
            // 加载懒加载的对象, 防止 session 在关闭之后无法读取到懒加载的对象
            // 但是会导致新的问题, 就是 controller 返回给前端对象时, 会倒是回调 json 序列化的情况
            // 需要添加新的注解 @JsonIdentityInfo(generator = ObjectIdGenerators.PropertyGenerator.class, property = "id")
            Hibernate.initialize(sysUserRole.getRole());
        }
        return user;
    }
}
```



```java
@RestController
@Slf4j
public class IndexController {

    @GetMapping("index")
    public Map<String, Object> index(Authentication authentication) {
        Map<String, Object> objects = new HashMap<>();
        Collection<? extends GrantedAuthority> roleList = authentication.getAuthorities();
        Object credentials = authentication.getCredentials();
        Object principal = authentication.getPrincipal();
        Object details = authentication.getDetails();
        String name = authentication.getName();
        objects.put("roleList", roleList);
        objects.put("credentials", credentials);
        objects.put("principal", principal);
        objects.put("details", details);
        objects.put("name", name);
        return objects;
    }

}
```



```java
@SpringBootApplication
public class JpaStartApplication {

	public static void main(String[] args) throws Exception {
		SpringApplication.run(JpaStartApplication.class, args);
	}

}
```



![image-20221117204541746](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211172045974.png)



## SpringSecurity认证流程



![spring-security认证流程图](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211180820279.png)

> 小黑: "认证流程前面已经分析过了，这里就不再分析了。"
>
> 小黑: "说白了就是从request中读取客户输入的用户名和密码和我们保存在数据库中的用户名和密码进行比较。最后保存在`SecurityContextHolder`的里面。"

### AuthenticationManager认证管理器



定义了SpringSecurity要如何执行认证操作.



```java
public interface AuthenticationManager {
	Authentication authenticate(Authentication authentication) throws AuthenticationException;
}
```



看注释, 是一个处理`Authentication`请求的接口



看接口函数, 传入`authentication`对象, 然后执行某些操作, 最后返回, 看异常好像是认证填充`authentication`对象的过程



看函数上面的注释:

尝试认证`Authentication`对象, 如果认证成功, 则返回填充了个`Authentication`对象(包含授予的角色)

`AuthenticationManager`必须遵守下列异常情况:

- `DisabledException`: 账户不可用必定抛出`DisabledException`, `AuthenticationManager`将会检测这个状态
- `LockedException`: 如果账户被锁定, 必定抛出`LockedException` 异常, 并且`AuthenticationManager` 可以测试账户锁定情况
- `BadCredentialsException`: 如果呈现的凭证错误, 抛出`BadCredentialsException`异常, 同时上面的异常也是可选的, `AuthenticationManager` 总是检测认证信息



看类族:

![image-20221118084351327](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211180843457.png)



用的最多的是上面的实现类



### AuthenticationProvider



针对不同的身份类型执行具体的身份认证.



![image-20221118085027482](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211180850606.png)



```java
/**
 * 指明AuthenticationProvider可以处理指定的Authentication实现
 */
public interface AuthenticationProvider {

   // 执行具体的身份认证
   Authentication authenticate(Authentication authentication) throws AuthenticationException;

   // 判断AuthenticationProvider是否支持传入的authentication
   boolean supports(Class<?> authentication);

}
```



这里我们挑选这个`DaoAuthenticationProvider`实现类研究, SpringSecurity默认使用`DaoAuthenticationProvider`



但是这个类没有`authenticate`函数, 该函数在`AbstractUserDetailsAuthenticationProvider`抽象类中存在



##### 先研究`AbstractUserDetailsAuthenticationProvider`



- `userCache`是一个用户缓存属性

  ![image-20221118153208119](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211181532270.png)
  ![image-20221118153146096](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211181531224.png)

- `hideUserNotFoundExceptions`: 是否隐藏用户未找到异常. 如果用户未找到一般情况下会告诉客户说"用户未找到", 但正常情况下为了安全应该告诉客户"用户名或密码未找到", 这样不会暴露更多的信息, 而该属性就是这个过程的开关, 从直接抛出`UsernameNotFoundException`异常改造成使用`BadCredentialsException`异常

  ![image-20221118153022770](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211181530071.png)

- `forcePrincipalAsString`: 是否强制将 `Principal` 转化成 `String`, 默认是 `false`, 如果设置成 `true`

  ![image-20221118153621128](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211181536274.png)

  - 将会从`User`对象变成 `User`对象的 `Username`字符串

- `preAuthenticationChecks`: 这个是一个用户账户检测, 检测账户是否被锁定, 是否过期等

- `postAuthenticationChecks`: 用户密码是否过期校验

- `additionalAuthenticationChecks`: 校验密码使用, 是一个抽象方法

  - ![image-20221118154810066](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211181548223.png)
  - 密码校验核心代码就在上面

- `authenticate`这个方法掌握了整个账户密码校验的过程

  ![image-20221118155010972](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211181550108.png)

  ```java
    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        // 明确用户名, 说白了拿到用户名 authentication.getName()
        String username = determineUsername(authentication);
        // 默认缓存已经使用, 所以不需要缓存了
        boolean cacheWasUsed = true;
        // 从缓存中拿 user 对象
        UserDetails user = this.userCache.getUserFromCache(username);
        // 缓存中没有数据的处理方式
        if (user == null) {
            // 结果缓存中没有数据, 说明需要缓存, 所以改为 false
            cacheWasUsed = false;
            try {
                // 拿 user 对象, 还记得前面基于 mybatis 章节的重写的 loadUserByUsername函数么? 就在这里头调用了
                user = retrieveUser(username, (UsernamePasswordAuthenticationToken) authentication);
            }
            // 找不到用户
            catch (UsernameNotFoundException ex) {
                this.logger.debug("Failed to find user '" + username + "'");
                // hideUserNotFoundExceptions默认为 true
                // 这里不执行下面抛出的 异常, 这里的异常是 UsernameNotFoundException
                if (!this.hideUserNotFoundExceptions) {
                    throw ex;
                }
                // 包装异常类型
                throw new BadCredentialsException(this.messages
                                                  .getMessage("AbstractUserDetailsAuthenticationProvider.badCredentials", "Bad credentials"));
            }
            Assert.notNull(user, "retrieveUser returned null - a violation of the interface contract");
        }
        // 缓存中有 user的处理方式
        try {
            // 缓存中拿到的 user 或者 从 retrieveUser 函数拿出来的 user  再次验证 是否过期, 是否锁定等
            this.preAuthenticationChecks.check(user);
            // 使用 passwordEncoder 进行 match 匹配
            additionalAuthenticationChecks(user, (UsernamePasswordAuthenticationToken) authentication);
        }
        // 认证异常
        catch (AuthenticationException ex) {
            if (!cacheWasUsed) {
                throw ex;
            }
            // 如果能走到这里的话
            // 那么就没有从缓存中拿到 user
            cacheWasUsed = false;
            // 拿到用户
            user = retrieveUser(username, (UsernamePasswordAuthenticationToken) authentication);
            this.preAuthenticationChecks.check(user);
            additionalAuthenticationChecks(user, (UsernamePasswordAuthenticationToken) authentication);
        }
        // 检测密码是否过期
        this.postAuthenticationChecks.check(user);
        if (!cacheWasUsed) {
            // 缓存
            this.userCache.putUserInCache(user);
        }
        Object principalToReturn = user;
        // 强制将Principal转换成String
        if (this.forcePrincipalAsString) {
            principalToReturn = user.getUsername();
        }
        // 密码校验成功, 将值什么的传递出去, 后续肯定是存储到SecurityHolder了
        return createSuccessAuthentication(principalToReturn, authentication, user);
    }
  ```

  ![image-20221118210500416](https://jsd.cdn.zzko.cn/gh/bangiao/blog_images@main/blog/202211182105633.png)

  ```java
    private void prepareTimingAttackProtection() {
        if (this.userNotFoundEncodedPassword == null) {
            this.userNotFoundEncodedPassword = this.passwordEncoder.encode(USER_NOT_FOUND_PASSWORD);
        }
    }
    
    private void mitigateAgainstTimingAttack(UsernamePasswordAuthenticationToken authentication) {
        if (authentication.getCredentials() != null) {
            String presentedPassword = authentication.getCredentials().toString();
            this.passwordEncoder.matches(presentedPassword, this.userNotFoundEncodedPassword);
        }
    }
  ```

  - 这两段代码如果没有研究透看起来就没啥用, 它的表面功能是在找到不到用户名的时候, 再次对`password`密码进行验证

  - 真正的目的是防止`Side-Channel Attack`(侧信道攻击), 大意是`hacker`通过验证和响应的时间来确定用户账户是否存在于数据库中, 因为验证用户和验证用户+密码的时间是不同的, 明显验证用户然后失败的时间较短, 验证用户名和密码的时间较长, 如果验证时间较长说明用户名正确, 数据库中有用户名



> 侧信道攻击: 不是暴力破解或是研究加密算法的弱点, 它是基于从密码系统的物理实现中获取信息, 比如时间, 功率消耗, 电磁泄漏等, 这些信息可被利用于对系统的进一步破解.



## 自动更新密码加密方式



> 小白: "假设我们的密码都是`MD5`的。那如果有一天`MD5`出现漏洞了怎么办？"
>
> 小黑: " Spring security提供了升级加密方式的方案，只要用户登录了他们自己的账号，那么它的密码加密方式将会被升级。比如从`MD5`升级到`bcrypt`"



使提供了这种密码加密方式升级的方案，我们只要简单地实现一个接口就可以了。

![image-20221227152514975](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212271803289.png)

上面这张图就是升级加密方式的源代码，可以看得出来这个`UserDetailsPasswordService`的作用，只要我们在`DaoAuthenticationProvider`这个类中设置了这个接口，那么并且这个密码还是可以升级的，那么我们就可以对其进行密码加密方式升级。



> 小白: "那我们现在要怎么提供一个这个接口，让spring security为我们升级加密方式呢？"
>
> 小黑: "它有三种方式配置密码加密升级服务。"



### 第一种方式



> 这种方式就是和这个`UserDetailsService`一起实现。也就是多接口实现

```java
public class UserService implements UserDetailsService, UserDetailsPasswordService {
	@Resource
	private UsersMapper usersMapper;
	
	/**
	 * 升级用户密码为当前加密方式
	 *
	 * @param user        要修改的用户, 这个用户必须有 id
	 * @param newPassword 新的密码, 该密码已经被 passwordEncoder 加密
	 * @return
	 */
	@Override
	public UserDetails updatePassword(UserDetails user, String newPassword) {
		if (user instanceof Users users) {
			users.setPassword(newPassword);
			usersMapper.updateByPrimaryKeySelective(users);
		}
		return user;
	}
	
	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		Optional<Users> optionalUsers = usersMapper.loadUserByUsername(username);
		return optionalUsers.orElse(null);
	}
}
```

这样就完成了密码的升级。

![image-20221227164226020](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212271803291.png)



只要你登录成功就会自动升级为`bcrypt`加密算法。

![image-20221227173030815](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212271803292.png)



> 小白: "为什么选择的是`bcrypt`算法而不是其他算法？"
>
> 小黑: "看源码他默认就是`bcrypt`算法。"

![image-20221227173425230](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212271803293.png)

![image-20221227173532933](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212271803294.png)



> 小黑: "所以你要修改成升级到其他加密算法也很简单, 自定义属于你的`DelegatingPasswordEncoder`, 也配置一个默认的加密方式, 然后添加到 Spring Bean 中就好了, 他会自动加载你自定义的`DelegatingPasswordEncoder`"
>
> 小黑: "另外, 你还需要注意, 在自定义`DelegatingPasswordEncoder`时, 需要确保你能够登录到你的系统中, 所以需要添加原先在数据库中需要升级的加密算法, 比如, 你数据库中原先的加密算法是`{noop}123456`, 那么你在自定义时, 也需要加上下图的这句话"

![image-20221227174333455](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212271803295.png)



### 第二种方式



![image-20221227175016517](https://raw.iqiq.io/bangiao/blog_images/main/blog/202212271803296.png)



可以直接自定义`UserDetailsPasswordService`实现, 并加入到Spring Bean中



```java
@Resource
private UsersMapper usersMapper;

// 这里也仅仅不去实现UserDetailsPasswordService罢了
@Bean
public UserService1 userService1() throws Exception {
    return new UserService1();
}

@Bean
public UserDetailsPasswordService userDetailsPasswordService() throws Exception {
    return (user, newPassword) -> {
       if (user instanceof Users users) {
          users.setPassword(newPassword);
          usersMapper.updateByPrimaryKeySelective(users);
       }
       return user;
    };
}
```



