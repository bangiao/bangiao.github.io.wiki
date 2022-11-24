---
title: "还用什么mybatis？这些方法不香么？不香"
date: 2022-11-07 0:19:34
categories: "ORM"
tags: 
    - mybatis
    - jpa
    - hibernate
    - XML
    - DSL
    - mysql
    - queryDSL
    - fluent mybatis
    - JPQL
theme: nico
---


# 各种玩法

1. 注解和XML方式
2. mybatis 的 SQL 语句构建器(不好用)
3. 整合mybatis-dynamic-sql(不好用)
4. fluent-mybatis(还不错, 但不推荐使用)
5. jpa + queryDSL(最舒服)

## 搭个基础架构



![image-20221107210959557](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211072109613.png)



User表：

```sql
CREATE TABLE USER (
 `id`			INT(11)NOT NULL AUTO_INCREMENT,
 `username` 	VARCHAR(32) NOT NULL COMMENT '用户名',
 `telephone`    VARCHAR(11) NOT NULL COMMENT '手机',
 `birthday`		DATETIME DEFAULT NULL COMMENT '生日',
 `gender`  		CHAR(1) DEFAULT NULL COMMENT '性别',
 `address` 		VARCHAR(256) DEFAULT NULL COMMENT '地址',
  PRIMARY KEY  (`id`)
) ENGINE=INNODB DEFAULT CHARSET=utf8mb4;
```



Account表：

```sql
CREATE TABLE `account` (
  `ID` int NOT NULL COMMENT '编号',
  `UID` int DEFAULT NULL COMMENT '用户编号',
  `MONEY` double DEFAULT NULL COMMENT '金额',
  PRIMARY KEY (`ID`),
  KEY `FK_Reference_8` (`UID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```



role表:

```sql
CREATE TABLE `role` (
  `ID` int NOT NULL COMMENT '编号',
  `ROLE_NAME` varchar(30) DEFAULT NULL COMMENT '职位',
  `ROLE_DESC` varchar(60) DEFAULT NULL COMMENT '描述',
  PRIMARY KEY (`ID`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```



user_role表:

```sql
CREATE TABLE `user_role` (
  `UID` int NOT NULL COMMENT '用户编号',
  `RID` int NOT NULL COMMENT '职位编号',
  PRIMARY KEY (`UID`,`RID`),
  KEY `FK_Reference_10` (`RID`),
  CONSTRAINT `FK_Reference_10` FOREIGN KEY (`RID`) REFERENCES `role` (`ID`),
  CONSTRAINT `FK_Reference_9` FOREIGN KEY (`UID`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```





```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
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
        <artifactId>spring-boot-devtools</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-boot-starter</artifactId>
        <version>3.5.2</version>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>druid</artifactId>
        <version>1.2.14</version>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
    </dependency>
    <dependency>
        <groupId>com.github.pagehelper</groupId>
        <artifactId>pagehelper-spring-boot-starter</artifactId>
        <version>1.4.5</version>
    </dependency>
    <dependency>
        <groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-extension</artifactId>
        <version>3.4.2</version>
    </dependency>
</dependencies>
```



application.yml

```yaml
server:
  port: 8080
spring:
  application:
    name: mybatis-base
  datasource:
    username: root
    password: 123456
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/jpa?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC
    type: com.alibaba.druid.pool.DruidDataSource
mybatis-plus:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl # mybatis plus sql控制台打印出来
  type-aliases-package: com.zhazha.xml.entity
  global-config:
    banner: off
```





使用EasyCode插件生成对应代码

![image-20221107211223266](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211072112350.png)



## 基操：XML 的方式





```java
@EqualsAndHashCode(callSuper = true)
@Data
public class User extends Model<User> {
	
	private Integer id;
	//用户名
	private String username;
	//手机
	private String telephone;
	//生日
	private Date birthday;
	//性别
	private String gender;
	//地址
	private String address;
	
	private Set<Account> accounts;
}
```



```java
@EqualsAndHashCode(callSuper = true)
@Data
public class Account extends Model<Account> {
	//编号
	private Integer id;
	//用户编号
	private Integer uid;
	//金额
	private Long money;
	
	private User user;
}
```



> 这里需要注意一个问题:
>
> 由于我们的代码都是由 EasyCode 插件生成, 所以所有的Dao代码都会继承一个BaseMapper接口, 继承这个接口
>
> ![image-20221108103020026](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211081031727.png)
>
> 之后`UserDao`的 `sql`都是由 `mybatis-plus`框架自动生成的, 生成的代码将会是这样`select id, username, telephone, birthday, gender, address, accounts from user u `, 这里有一个字段`accounts`并不是`user`表的字段
>
> ![image-20221108103552549](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211081035633.png)
>
> 所以如果我们不注意这点, 那么就会报错
>
> 而且我找了源码发现他是直接使用的 `User.class.getFields()` 这种方式拿到的字段, 基本上没有任何办法规避掉`accounts`
>
> 但是可以通过`@TableField(exist = false)` 这个注解实现, 我们只要:
>
> ```java
> @JsonInclude(value = JsonInclude.Include.NON_ABSENT)
> @TableField(exist = false)
> private Set<Account> accounts;
> ```
>
> 这样就不会报错了



```java
@EqualsAndHashCode(callSuper = true)
@Data
public class User extends Model<User> {
	
	private Integer id;
	//用户名
	private String username;
	//手机
	private String telephone;
	//生日
	private Date birthday;
	//性别
	private String gender;
	//地址
	private String address;
	
	@JsonInclude(value = JsonInclude.Include.NON_ABSENT)
	@TableField(exist = false)
	private Set<Account> accounts;
	
	@JsonInclude(value = JsonInclude.Include.NON_ABSENT)
	@TableField(exist = false)
	private Set<Role> roles;
	
	
	/**
	 * 获取主键值
	 *
	 * @return 主键值
	 */
	@Override
	protected Serializable pkVal() {
		return this.id;
	}
}
```



```java
@EqualsAndHashCode(callSuper = true)
@Data
public class Account extends Model<Account> {
	//编号
	private Integer id;
	//用户编号
	private Integer uid;
	//金额
	private Long money;
	
	@JsonInclude(value = JsonInclude.Include.NON_ABSENT)
	@TableField(exist = false)
	private User user;
	
	/**
	 * 获取主键值
	 *
	 * @return 主键值
	 */
	@Override
	protected Serializable pkVal() {
		return this.id;
	}
}
```



```java
@EqualsAndHashCode(callSuper = true)
@Data
public class Role extends Model<Role> {
	//编号
	private Integer id;
	//职位
	private String roleName;
	//描述
	private String roleDesc;
	
	@JsonInclude(value = JsonInclude.Include.NON_ABSENT)
	@TableField(exist = false)
	private List<User> users;
	
	/**
	 * 获取主键值
	 *
	 * @return 主键值
	 */
	@Override
	protected Serializable pkVal() {
		return this.id;
	}
}
```



```java
@EqualsAndHashCode(callSuper = true)
@Data
public class UserRole extends Model<UserRole> {
	//用户编号
	private Integer uid;
	//职位编号
	private Integer rid;
	
	/**
	 * 获取主键值
	 *
	 * @return 主键值
	 */
	@Override
	protected Serializable pkVal() {
		return this.uid;
	}
}
```





> `@JsonInclude(value = JsonInclude.Include.NON_ABSENT)` 注解可以在json序列化的时候省略 null的字段和 `Optional.isEmpty`的字段

### 一对多

```xml
<resultMap type="com.zhazha.xml.entity.User" id="UserMap">
    <result property="id" column="id" jdbcType="INTEGER"/>
    <result property="username" column="username" jdbcType="VARCHAR"/>
    <result property="telephone" column="telephone" jdbcType="VARCHAR"/>
    <result property="birthday" column="birthday" jdbcType="TIMESTAMP"/>
    <result property="gender" column="gender" jdbcType="VARCHAR"/>
    <result property="address" column="address" jdbcType="VARCHAR"/>
</resultMap>

<resultMap id="CustomMap" type="user" extends="UserMap">
    <collection property="accounts" ofType="account" autoMapping="true">
        <result property="id" column="aid" jdbcType="INTEGER"/>
    </collection>
    <collection property="roles" ofType="role" autoMapping="true">
        <result property="id" column="rid" jdbcType="INTEGER"/>
    </collection>
</resultMap>
```



UserDao：

```java
@Select("select *, a.ID as aid from orm.user u join orm.account a where a.UID = u.id")
	@ResultMap(value = "UserMap")
	List<User> findUserAccount();
```



![image-20221108005034087](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211080050200.png)



> 注意看上面的代码, sql语句中的 `aid` 和 `resultMap` 中的 `column="aid"` 相同, 如果不这么做, 那么 `account`的 `id` 查询出来的结果将会是 `user` 的 `id`和`account`的 `id`相同, 如下图:



![image-20221108005311918](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211080053051.png)



修改了之后，将会是这样：

![image-20221108005442087](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211080054187.png)



这样才是正确结果



### 多对一



AccountDao.xml：

```xml
<resultMap type="com.zhazha.xml.entity.Account" id="AccountMap">
    <result property="id" column="ID" jdbcType="INTEGER"/>
    <result property="uid" column="UID" jdbcType="INTEGER"/>
    <result property="money" column="MONEY" jdbcType="INTEGER"/>
    <association property="user" autoMapping="true">
        <result property="id" column="UID" jdbcType="INTEGER"/>
    </association>
</resultMap>
```



AccountDao：

```java
@Select("select * from orm.account a join orm.user u on u.id = a.UID")
@ResultMap("AccountMap")
List<Account> findAccountUser();
```



![image-20221108005906803](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211080059892.png)



这里将 `Account` 对象 `UID` 的值存储在 `User` 对象的 `id` 上, 因为他们两个的值是相同的



![image-20221108010106966](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211080101042.png)



这样看起来也不是很麻烦



当然也可以直接这么搞，这样不需要使用 `autoMapping`



```xml
<resultMap type="com.zhazha.xml.entity.User" id="UserMap">
    <result property="id" column="id" jdbcType="INTEGER"/>
    <result property="username" column="username" jdbcType="VARCHAR"/>
    <result property="telephone" column="telephone" jdbcType="VARCHAR"/>
    <result property="birthday" column="birthday" jdbcType="TIMESTAMP"/>
    <result property="gender" column="gender" jdbcType="VARCHAR"/>
    <result property="address" column="address" jdbcType="VARCHAR"/>
    <collection property="accounts" resultMap="com.zhazha.xml.dao.AccountDao.AccountMap"/>
</resultMap>
```

> 但是这样还是会存在 `account` 的 `id` 等于 `user` `id` 的问题



### 为什么不推荐使用`autoMapping`?



很多人都会说 `autoMapping` 慎用，但我觉得这和C语言的goto语句一样, 并不是不可以用



而是在使用前需要将其架在一个方框下面



## 基操：对象继承方式多表查询



```java
@EqualsAndHashCode(callSuper = true)
@Data
public class UserAccount extends User {
	private Double money;
}
```



```java
public interface UserDao extends BaseMapper<User> {
	@Select("select u.*, a.MONEY from orm.user u join orm.account a on u.id = a.UID")
	List<UserAccount> listUserAccount();
}
```



```java
@Resource
private UserDao userDao;

@Test
void listUserAccount() {
    PageHelper.startPage(20, 10);
    List<UserAccount> userAccounts = userDao.listUserAccount();
    System.err.println(userAccounts);
}
```



![image-20221107211729135](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211072117236.png)



## 使用mybatis SQL 语句构建器(不好用)



> 不好用, 简单过下



官方文档: [mybatis – MyBatis 3 | SQL 语句构建器](https://mybatis.org/mybatis-3/zh/statement-builders.html)



如果你仔细研究mybatis官方, 你会发现这项功能的本质就是字符串拼接



借助注解在Mapper接口上的`@xxxProvider`(例如`@SelectProvider`), 代替原先的注解`@Select`提供用户自定义 `sql语句` 

该`@SelectProvider`注解的`value`属性可以标记一个类名, `method`标记一个函数名

类似于:

```java
@SelectProvider(value = UserDaoProvider.class, method = "findUser")
	List<User> findUser(@Param("gender") String gender, @Param("address") String address);
```

而`UserDaoProvider`类是这样:

```java
public class UserDaoProvider {
    public static String findUser() {
        return new SQL()
                .SELECT("*")
                .FROM("user u")
                .WHERE("u.gender = #{gender}")
                .WHERE("address like concat(#{address}, '%')")
                .toString();
    }
}
```



> 记住这里需要注意类是`public类`, 函数是 `static public 函数`



同时`UserDaoProvider`类也可以实现`ProviderMethodResolver`接口以实现不指定`method`就能找到函数名

```java
public class UserDaoProvider implements ProviderMethodResolver {
    public static String findUser() {
        return new SQL()
                .SELECT("*")
                .FROM("user u")
                .WHERE("u.gender = #{gender}")
                .WHERE("address like concat(#{address}, '%')")
                .toString();
    }
}
```



> 太麻烦了, 我还不如用字符串拼接



```java
@SelectProvider(value = UserDaoProvider.class)
List<User> findUser(@Param("gender") String gender, @Param("address") String address);
```



```java
@Test
void findUser() throws JsonProcessingException {
    List<User> userList = userDao.findUser("女", "122");
    System.err.println(objectMapper.writeValueAsString(userList));
}
```



![image-20221108192619171](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211081927887.png)



## 整合mybatis-dynamic-sql(不好用)



### 需要做什么?



修改mybatis generator项目, 然后生成代码



新建一个项目叫做 mybatis_generator



然后导入 

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
    </dependency>
    <dependency>
        <groupId>org.mybatis.dynamic-sql</groupId>
        <artifactId>mybatis-dynamic-sql</artifactId>
        <version>1.4.1</version>
    </dependency>
    <dependency>
        <groupId>org.mybatis.generator</groupId>
        <artifactId>mybatis-generator-core</artifactId>
        <version>1.4.1</version>
    </dependency>
    <dependency>
        <groupId>org.mybatis.generator</groupId>
        <artifactId>mybatis-generator-maven-plugin</artifactId>
        <version>1.4.1</version>
    </dependency>
    <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>2.2.2</version>
    </dependency>
    <dependency>
        <groupId>com.alibaba</groupId>
        <artifactId>druid</artifactId>
        <version>1.2.14</version>
    </dependency>
</dependencies>
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```



紧接着创建`generatorConfig.xml`:

![image-20221109003759785](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090038377.png)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE generatorConfiguration PUBLIC "-//mybatis.org//DTD MyBatis Generator Configuration 1.0//EN"
        "http://mybatis.org/dtd/mybatis-generator-config_1_0.dtd">
<generatorConfiguration>
    <!--Mybatis Generator目前有5种运行模式，分别为：MyBatis3DynamicSql、MyBatis3Kotlin、MyBatis3、MyBatis3Simple、MyBatis3DynamicSqlV1。-->
    <context id="springboot-base" targetRuntime="MyBatis3DynamicSql">
        <commentGenerator>
            <!-- 是否去除自动生成的注释 true：是 ： false:否 -->
            <property name="suppressAllComments" value="true"/>
        </commentGenerator>
        <jdbcConnection
                connectionURL="jdbc:mysql://127.0.0.1:3306/orm?tinyInt1isBit=false&amp;useUnicode=true&amp;characterEncoding=utf-8&amp;serverTimezone=Asia/Shanghai&amp;nullCatalogMeansCurrent=true"
                driverClass="com.mysql.cj.jdbc.Driver"
                userId="root"
                password="root"/>

        <javaTypeResolver>
            <!-- 默认false，把JDBC DECIMAL 和 NUMERIC 类型解析为 Integer， 为 true时把JDBC DECIMAL
            和 NUMERIC 类型解析为java.math.BigDecimal -->
            <property name="forceBigDecimals" value="false"/>
            <!--是否试用jdk8时间类-->
            <property name="useJSR310Types" value="true"/>
        </javaTypeResolver>

        <!-- targetProject:生成PO类的位置 -->
        <javaModelGenerator
                targetPackage="com.zhazha.dynamic.entity"
                targetProject="src/main/java">
            <!-- enableSubPackages:是否让schema作为包的后缀 -->
            <property name="enableSubPackages" value="false"/>
            <!-- 从数据库返回的值被清理前后的空格 -->
            <property name="trimStrings" value="true"/>
        </javaModelGenerator>

        <!-- targetProject:mapper映射文件生成的位置 -->
        <sqlMapGenerator targetPackage="mapper"
                         targetProject="src/main/resources">
            <!-- enableSubPackages:是否让schema作为包的后缀 -->
            <property name="enableSubPackages" value="false"/>
        </sqlMapGenerator>

        <!-- targetPackage：mapper接口生成的位置 -->
        <javaClientGenerator
                targetPackage="com.zhazha.dynamic.mapper"
                targetProject="src/main/java" type="XMLMAPPER">
            <!-- enableSubPackages:是否让schema作为包的后缀 -->
            <property name="enableSubPackages" value="false"/>
        </javaClientGenerator>

        <!--生成全部表tableName设为%-->
        <table tableName="%"/>

        <!-- 指定数据库表
  schema:数据库的schema,可以使用SQL通配符匹配。如果设置了该值，生成SQL的表名会变成如schema.tableName的形式。
  domainObjectName:生成对象的基本名称。如果没有指定，MBG会自动根据表名来生成名称。
  -->
<!--        <table schema="" tableName="" domainObjectName=""/>-->
    </context>
</generatorConfiguration>

```



创建MybatisGenerator:



```java
import org.mybatis.generator.api.MyBatisGenerator;
import org.mybatis.generator.config.Configuration;
import org.mybatis.generator.config.xml.ConfigurationParser;
import org.mybatis.generator.internal.DefaultShellCallback;

import java.io.InputStream;
import java.util.ArrayList;
import java.util.List;

public class MybatisGenerator {
    public static void main(String[] args) {
        //MBG 执行过程中的警告信息
        List<String> warnings = new ArrayList<>();
        //读取我们的 MBG 配置文件
        try (InputStream is = MybatisGenerator.class.getResourceAsStream("/mybatis/generatorConfig.xml")) {
            ConfigurationParser cp = new ConfigurationParser(warnings);
            Configuration config = cp.parseConfiguration(is);
            //当生成的代码重复时，不要覆盖原代码
            DefaultShellCallback callback = new DefaultShellCallback(false);
            //创建 MBG
            MyBatisGenerator myBatisGenerator = new MyBatisGenerator(config, callback, warnings);
            //执行生成代码
            myBatisGenerator.generate(null);
            //输出警告信息
            for (String warning : warnings) {
                System.out.println(warning);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

```



直接运行就能生成 mybatis-dynamic 的代码, 而不是 Example 那一套了



![image-20221109004001973](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090040119.png)



![image-20221109004021457](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090040835.png)



![image-20221109004043957](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090040059.png)



使用也非常简单



1. 静态导入

```java
import static com.zhazha.dynamic.mapper.UserDynamicSqlSupport.user;
import static org.mybatis.dynamic.sql.SqlBuilder.select;
```

2. 入门代码

```java
@Test
public void test01() throws Exception {
    var dsl = select(user.allColumns())
        .from(user)
        .limit(10)
        .offset(20)
        .build()
        .render(RenderingStrategies.MYBATIS3);
    List<User> userList = userMapper.selectMany(dsl);
    System.err.println(objectMapper.writeValueAsString(userList));
}
```



> 还是不好用, 多表关联还是得配置`ResultMap`, 还不如 XML 方式, 这种方法就不要看了





## 整合fluent-mybatis（还是不推荐）



> 文档地址：https://toscode.gitee.com/fluent-mybatis/fluent-mybatis/wikis

### fluent mybatis特性



![FluentMybatis特性](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090103538.png)

### fluent mybatis原理

![FluentMybatis原理](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090105235.png)



### quick start

#### 1. 导入必要的依赖

```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <scope>provided</scope>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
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
    <version>2.2.2</version>
</dependency>
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>druid</artifactId>
    <version>1.2.14</version>
</dependency>
<dependency>
    <groupId>com.github.atool</groupId>
    <artifactId>fluent-mybatis</artifactId>
    <version>1.9.8</version>
</dependency>
<dependency>
    <groupId>com.github.atool</groupId>
    <artifactId>fluent-mybatis-processor</artifactId>
    <scope>provided</scope>
    <version>1.9.8</version>
</dependency>
<dependency>
    <groupId>com.github.pagehelper</groupId>
    <artifactId>pagehelper-spring-boot-starter</artifactId>
    <version>1.4.5</version>
</dependency>
```



#### 2. 生成必要代码



```java
import cn.org.atool.generator.FileGenerator;
import cn.org.atool.generator.annotation.Table;
import cn.org.atool.generator.annotation.Tables;
import org.junit.jupiter.api.Test;

public class EntityGeneratorDemo {
    // 数据源 url
    static final String url = "jdbc:mysql://localhost:3306/orm?useUnicode=true&characterEncoding=utf8";
    // 数据库用户名
    static final String username = "root";
    // 数据库密码
    static final String password = "123456";


    @Test
    public void generate() throws Exception {
        // 引用配置类，build方法允许有多个配置类
        FileGenerator.build(Empty.class);
    }

    @Tables(
            // 设置数据库连接信息
            url = url, username = username, password = password,
            // 设置entity类生成src目录, 相对于 user.dir
            srcDir = "src/main/java",
            // 设置entity类的package值
            basePack = "com.zhazha.fluent",
            // 设置dao接口和实现的src目录, 相对于 user.dir
            daoDir = "src/main/java",
            // 设置哪些表要生成Entity文件
            tables = {@Table(value = {"account", "user"})}
    )
    static class Empty { //类名随便取, 只是配置定义的一个载体
    }
}
```



> 记得修改必要的代码



执行后会创建下面两个包



![image-20221109015047193](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090150289.png)



> 代码生成完毕, 发现报错了, 编译下项目, 这样就可以在 target 目录下找到
>
> ![image-20221109015240564](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090152688.png)
>
> 
>
> 如果`annotations`不是蓝色图标，可以点击这里
>
> ![image-20221109015143855](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090151983.png)
>
> 如果还不是还可以这样：
>
> ![image-20221109122529326](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211091230265.png)





#### 3. 给启动类添加Mapper扫描注解



```java
import org.mybatis.spring.annotation.MapperScan;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@MapperScan({"com.zhazha.fluent.mapper"})
@SpringBootApplication
public class FluentApplication {

	public static void main(String[] args) throws Exception {
		SpringApplication.run(FluentApplication.class, args);
	}

}
```



![image-20221109015503967](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211090155138.png)





#### 4. 添加application配置



```yaml
server:
  port: 8080
spring:
  application:
    name: fluent-mybatis-demo
  datasource:
    username: root
    password: 123456
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://127.0.0.1:3306/orm?characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useUnicode=true&useSSL=false&serverTimezone=UTC
    type: com.alibaba.druid.pool.DruidDataSource
mybatis:
  configuration:
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
    map-underscore-to-camel-case: true
    lazy-loading-enabled: true
  type-aliases-package: com.zhazha.fluent.entity
  mapper-locations: classpath*:/mapper/**/*.xml
```



#### 5. 添加fluent mybatis必要的Bean



```java
import cn.org.atool.fluent.mybatis.spring.MapperFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class FluentConfig {

    @Bean
    public MapperFactory mapperFactory() {
        return new MapperFactory();
    }

}
```



#### 6. 使用



```java
@Test
public void test01() throws Exception {
    // 取分页第一个， 否则下面的 findOne 会报错
    PageHelper.startPage(1, 1);
    UserQuery query = UserQuery.query();
    query.where()
        .username()
        .startWith("s", false)
        .end();
    UserEntity user = userMapper.findOne(query);
    System.out.println(user);
}
```



```java
@Test
public void test04() throws Exception {
    // 关联 user 和 account 表
    PageHelper.startPage(1, 10);
    UserQuery userQuery = UserQuery.query().select("id");
    AccountQuery accountQuery = AccountQuery.query().where.id().isNull().end();
    var joinQuery = JoinBuilder.from(userQuery)
        .leftJoin(accountQuery).on(userQuery1 -> userQuery1.where.id(), accountQuery1 -> accountQuery1.where.uid()).endJoin()
        .build();
    // 查询表
    List<Map<String, Object>> mapList = userMapper.listMaps(joinQuery);
    // 批量添加 account 对象
    Random random = new Random(10000000);
    ArrayList<AccountEntity> accountEntities = new ArrayList<>();
    mapList.forEach(stringObjectMap -> {
        Integer id = (Integer) stringObjectMap.get("id");
        AccountEntity accountEntity = new AccountEntity();
        accountEntity.setMoney(random.nextDouble()).setUid(id);
        accountEntities.add(accountEntity);
    });
    int i = accountMapper.insertBatchWithPk(accountEntities);
    System.out.println(i);
}
```



使用类sql语句关联查询：

```java
@Test
public void test05() throws Exception {
    PageHelper.startPage(1, 10);
    var userSql = new FreeQuery("user", "u").select("u.*");
    FreeQuery accountSql = new FreeQuery("account", "a").select("a.*").orderBy.asc("a.id").end();
    JoinQuery query = JoinBuilder.from(userSql)
        .join(accountSql).onEq("u.id", "a.uid").endJoin().build();
    List<Map<String, Object>> mapList = userMapper.listMaps(query);
    System.err.println(JSONUtil.toJsonStr(mapList));
}
```



### 存在的问题



我们在试试这个sql：

```sql
select *
from user u
join user_role ur on u.id = ur.UID
join role r on r.ID = ur.RID
where u.gender = '女' and r.ID = 2;
```





```java
@Test
public void test07() throws Exception {
    UserQuery userQuery = new UserQuery().select("*").where.gender().eq("女").end();
    UserRoleQuery userRoleQuery = new UserRoleQuery("ur");
    RoleQuery roleQuery = new RoleQuery().where.id().eq(2).end();
    var query = JoinBuilder.from(userQuery)
        .join(userRoleQuery).on(userQuery1 -> userQuery1.where.id(), userRoleQuery1 -> userRoleQuery1.where.uid()).endJoin()
        .join(roleQuery).onEq(UserRoleEntity::getRid, RoleEntity::getId).endJoin()
        .build();
    List<Map<String, Object>> mapList = userMapper.listMaps(query);
    System.err.println(JSONUtil.toJsonStr(mapList));
}
```



> 但是报错了
>
> ![image-20221110010340087](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211100103212.png)
>
> 参数类型不匹配：
>
> ![image-20221110005601742](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211100056862.png)



尝试这样：

```java
@Test
public void test07() throws Exception {
    UserQuery userQuery = new UserQuery("u").select("*").where.gender().eq("女").end();
    UserRoleQuery userRoleQuery = new UserRoleQuery("ur");
    RoleQuery roleQuery = new RoleQuery("r").where.id().eq(2).end();
    var query = JoinBuilder.from(userQuery)
        .join(userRoleQuery).on(userQuery1 -> userQuery1.where.id(), userRoleQuery1 -> userRoleQuery1.where.uid()).endJoin()
        .join(roleQuery).onEq("r.id", "ur.rid").endJoin()
        .build();
    List<Map<String, Object>> mapList = userMapper.listMaps(query);
    System.err.println(JSONUtil.toJsonStr(mapList));
}
```



查询成功



![image-20221110010718102](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211100107216.png)



但，有必要这样么？



为什么不使用MybatisCodeHelper插件呢？



**![](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101426078.png)**

都可以生成



```java
@ResultMap("CustomMap")
	List<User> selectAllJoinRole(@Param("gender") String gender, @Param("roleId") Integer roleId);
```



```xml
<select id="selectAllJoinRole" resultMap="CustomMap">
    select *
    from user u
    join user_role ur on u.id = ur.UID
    join role r on r.ID = ur.RID
    where u.gender = #{gender}
          and r.ID = #{roleId}
</select>
```





## JPA



### JPA是什么？



JPA是一套API， 用户java持久层使用的API，更准确的说，jpa是一套用于持久层的规范（接口）



### JPA和hibernate的关系



hibernate是ORM，它只是较好的实现了JPA规范



换句话说， JPA相当于规定了接口，hibernate则是实现类，只不过hibernate提供了更多的功能罢了



### JPA怎么玩？



#### 安装插件



JPA Buddy 插件：必备，方便很多，新版本收费，可以选择旧点的版本



![image-20221110193957265](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101939432.png)



#### 创建Entity



![image-20221110194038117](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101940229.png)

鼠标右键表，选择

![image-20221110194105920](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101941009.png)

选择 DB connection，项目

填写好生成代码的包位置

最后选择 Mapped Relations和Tables



![image-20221110194311429](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101943551.png)



代码生成成功

![image-20221110194226030](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101942133.png)

分配数据源

![image-20221110194426871](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101944970.png)



![image-20221110194459761](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101944865.png)

添加Lombok注解

![image-20221110194529079](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101945207.png)



![image-20221110194551413](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101945520.png)



![image-20221110194610426](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101946560.png)

生成repository代码：

![image-20221110194710643](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211101947771.png)



### 多表关联



#### 一对多关系



![image-20221110214323266](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211102143370.png)



思路：

user肯定需要一个account集合，表示一对多

account需要一个user表示一对一

综合依赖就是一对多关系

![image-20221110215246072](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211102152219.png)

- user肯定需要一个account集合，表示一对多

![image-20221110214742479](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211102147703.png)

但不行啊，你得告诉JPA，一对多对应着`Account`对象那边的哪个字段？

![image-20221110220047897](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211102200029.png)



好像可以了？试试



##### JPQL方案



把这个sql语句使用jpa的方式实现出来

![image-20221111095607779](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110956351.png)



```sql
SELECT
	avg( a.money ) AS money,
	u.username AS username 
FROM
	account a
	INNER JOIN USER u ON ( u.id = a.uid ) 
WHERE
	u.gender = '女' 
GROUP BY
	u.username
```



首先是JPQL的方式:

```java
public interface AccountRepository extends JpaRepository<Account, Integer>, JpaSpecificationExecutor<Account> {
	
	@Query("select new com.zhazha.jpa.entity.AccountDto(avg(a.money), u.username) \n" +
			       "from Account a join User u on u.id=a.uid where u.gender=:gender \n" +
			       "group by u.username ")
	List<AccountDto> avgMoneyByGender(@Param("gender") char gender);
}
```

![image-20221111095706527](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110957638.png)



查询出来的数据基本没什么问题



![image-20221111102318890](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211111023099.png)



##### 原生sql方案



AccountRepository:

```java
@Query(value = "select avg(a.MONEY) as money, u.username from account a join user u on u.id = a.UID where u.gender=:gender group by u.username", nativeQuery = true)
	List<AccountDto> nativeAvgMoneyByGender(@Param("gender") char gender);
```





```java
@Test
void nativeAvgMoneyByGender() {
    List<AccountDto> accountList = accountRepository.nativeAvgMoneyByGender('女');
    System.err.println(JSONUtil.toJsonStr(accountList));
}
```



这样会报错, 因为 `AccountDto` 不是JPA的 `Entity`



网站找过解决方案, 不过都很麻烦(有点像写了个Mybatis的 ResultMap 比这还麻烦)

![image-20221111102721206](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211111027342.png)



第一步:

AccountRepository: 

```java
@Query(nativeQuery = true)
List<AccountDto> nativeAvgMoneyByGender(@Param("gender") char gender);
```



第二步:

```java
@NamedNativeQuery(name = "Account.nativeAvgMoneyByGender",
		query = "select avg(a.MONEY) as money, u.username from account a join user u on u.id = a.UID where u.gender=:gender group by u.username",
		resultSetMapping = "Mapping.AccountDto")
@SqlResultSetMapping(name = "Mapping.AccountDto",
		classes = @ConstructorResult(targetClass = AccountDto.class,
				columns = {@ColumnResult(name = "money"),
						@ColumnResult(name = "username")}))
```

![image-20221111105149867](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211111051017.png)



第三步:

```java
@Test
void nativeAvgMoneyByGender() {
    List<AccountDto> accountList = accountRepository.nativeAvgMoneyByGender('女');
    System.err.println(JSONUtil.toJsonStr(accountList));
}
```



这样就成功了



![image-20221111105336113](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211111053221.png)



##### 动态查询



这种方式不需要另外写sql语句了, 我也没用过



```java
@Test
public void test03() throws Exception {
    List<Account> accountList = accountRepository.findAll((root, query, criteriaBuilder) -> {
        ArrayList<Predicate> predicates = new ArrayList<>();
        Join<Object, Object> user = root.join("user");
        predicates.add(criteriaBuilder.like(user.get("username"), "黄%"));
        predicates.add(criteriaBuilder.equal(user.get("gender"), '男'));
        return query.where(predicates.toArray(new Predicate[0])).getRestriction();
    });
    accountList.forEach(System.err::println);
}
```



#### 其他多对多关系



> 其他多表关联我就不一一举例了, 可以看注解的注释
>
> 比如 `OneToOne` 注解内的注释, 列举了三种适应场景
>
> 外键关系的`OneToOne`
>
> ![image-20221112020042319](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120200843.png)
>
> 主键相同的`OneToOne`
>
> ![image-20221112020112527](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120201745.png)
>
> 从可嵌入的类到其他`Entity`之间的`OneToOne`关系
>
> ![image-20221112020128900](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120201057.png)
>
> 而`OneToMany`也是罗列了三种情况, 泛型, 非泛型和单向的`OneToMany`关系

### 存在的问题



看了点皮毛是不是觉得JPA也就这样?



确实, 不仅更难用了, 还得纠结多表关联注解的选择



有什么办法简化么?



### QueryDSL



#### 是什么?



官方地址:[Querydsl - Unified Queries for Java](http://querydsl.com/)



QueryDSL仅仅是一个通用的查询框架，专注于通过Java API构建类型安全的SQL查询。



Querydsl可以通过一组通用的查询API为用户构建出适合不同类型ORM框架或者是SQL的查询语句，也就是说QueryDSL是基于各种ORM框架以及SQL之上的一个通用的查询框架。



借助QueryDSL可以在任何支持的ORM框架或者SQL平台上以一种通用的API方式来构建查询。目前QueryDSL支持的平台包括JPA,JDO,SQL,Mongodb 等等



#### 冰山一角



简单看看 queryDSL值不值得学

同样是前面的sql 在 queryDSL 下可以这么玩

```java
@Test
public void test01() throws Exception {
    QAccount qAccount = QAccount.account;
    QUser qUser = QUser.user;
    List<Tuple> tupleList = jpaQuery.select(qAccount.money, qUser.username).from(qAccount)
        .join(qUser).on(qUser.id.eq(qAccount.uid))
        .where(qUser.gender.eq('女'))
        .groupBy(qUser.username)
        .fetch();
    
    List<AccountDto> accountDtoList = tupleList.stream().map(tuple -> {
        Double money = tuple.get(qAccount.money);
        String username = tuple.get(qUser.username);
        return new AccountDto(money, username);
    }).collect(Collectors.toList());
    // 多余代码
    accountDtoList.forEach(System.out::println);
}
```

> 完整代码在后面有, 这里只是给你看看好不好用

#### 怎么玩?



导入依赖

```xml
<!-- querydsl -->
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
```



`JPAAnnotationProcessor` 找到注解了`javax.persistence.Entity`的领域类型, 并且为领域类型生成查询代码

如果你在`entity`对象上使用 `Hibernate` 注解, 你应该使用`APT processor`(依赖) `com.querydsl.apt.hibernate.HibernateAnnotationProcessor`代替

maven 运行 `clean install`  接着你将会获得在 `target/generated-sources/java`目录中生成的查询类

如果你使用 eclipse, 运行 `mvn eclipse:eclipse` 以更新你的Eclipse项目, 令你得项目包含`target/generated-sources/java`目录作为 源码目录

现在, 你可以去构造一个JPQL查询实例和查询领域对象的Model实例



> 记住, 生成的代码需要设置下
>
> ![image-20221112032801841](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120328969.png)
>
> ![image-20221112032830797](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120328948.png)
>
> ![image-20221112032845157](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120328289.png)



现在还记得前面的这个sql语句么?

```sql
SELECT
	avg( a.money ) AS money,
	u.username AS username 
FROM
	account a
	INNER JOIN USER u ON ( u.id = a.uid ) 
WHERE
	u.gender = '女' 
GROUP BY
	u.username
```



用 queryDSL 怎么玩?

非常简单



事先需要创建好对象 `JPAQueryFactory`

```java
@SpringBootTest
class AccountTest {
	
	@PersistenceContext
	private EntityManager entityManager;
	private JPAQueryFactory jpaQueryFactory;
	private JPAQuery<Void> jpaQuery;
	
	@BeforeEach
	void setUp() {
		jpaQuery = new JPAQuery<>(this.entityManager);
		jpaQueryFactory = new JPAQueryFactory(this.entityManager);
	}
	
	@AfterEach
	void tearDown() {
	}
}
```



> 注意: ![image-20221112033306854](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120333972.png)
>
> 这两个对象可以无缝衔接, 两个都可以用
>
> github上是这样: 
>
> ![image-20221112033435997](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120334144.png)
>
> 官网这边也稍微讲了点
>
> ![image-20221112034013476](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120340597.png)
>
> ![image-20221112034409334](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120344478.png)
>
> 上面那句话也讲了 `JPAQueryFactory` 会获取`JPAQuery`对象



```java
@Test
public void test01() throws Exception {
    QAccount qAccount = QAccount.account;
    QUser qUser = QUser.user;
    List<Tuple> tupleList = jpaQuery.select(qAccount.money, qUser.username).from(qAccount)
        .join(qUser).on(qUser.id.eq(qAccount.uid))
        .where(qUser.gender.eq('女'))
        .groupBy(qUser.username)
        .fetch();
    List<AccountDto> accountDtoList = tupleList.stream().map(tuple -> {
        Double money = tuple.get(qAccount.money);
        String username = tuple.get(qUser.username);
        return new AccountDto(money, username);
    }).collect(Collectors.toList());
    accountDtoList.forEach(System.out::println);
}
```



#### 提高测试效率



为了提高测试代码执行的效率, 绕过 springboot 那一套, 需要做个简单的改造



在 `META-INF` 下创建`persistence.xml`



```xml
<persistence xmlns="http://java.sun.com/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://java.sun.com/xml/ns/persistence http://java.sun.com/xml/ns/persistence/persistence_2_0.xsd"
             version="2.0">
    <persistence-unit name="JPADemo" transaction-type="RESOURCE_LOCAL">
        <!--配置JPA规范的服务提供商 -->
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
        <properties>
            <property name="hibernate.dialect" value="org.hibernate.dialect.MySQL8Dialect"/>
            <property name="javax.persistence.jdbc.driver" value="com.mysql.cj.jdbc.Driver"/>
            <property name="javax.persistence.jdbc.url"
                      value="jdbc:mysql://127.0.0.1:3306/orm?characterEncoding=utf8&amp;connectTimeout=1000&amp;socketTimeout=3000&amp;autoReconnect=true&amp;useUnicode=true&amp;useSSL=false&amp;serverTimezone=UTC"/>
            <property name="javax.persistence.jdbc.user" value="root"/>
            <property name="javax.persistence.jdbc.password" value="123456"/>
            <property name="hibernate.show_sql" value="true"/>
            <property name="hibernate.format_sql" value="true"/>
        </properties>
    </persistence-unit>
</persistence>
```



```java
import com.querydsl.core.Tuple;
import com.querydsl.jpa.impl.JPAQueryFactory;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import javax.persistence.EntityManager;
import javax.persistence.EntityManagerFactory;
import javax.persistence.Persistence;
import java.util.List;

public class JPATest {
	private EntityManager entityManager;
	private JPAQueryFactory jpaQueryFactory;
	
	@Test
	public void test01() throws Exception {
		QAccount qAccount = QAccount.account;
		QUser qUser = QUser.user;
		List<Tuple> tupleList = jpaQueryFactory.select(qAccount.money, qUser.username).from(qAccount)
				.join(qUser).on(qUser.id.eq(qAccount.uid))
				.where(qUser.gender.eq('女'))
				.groupBy(qUser.username)
				.fetch();
		tupleList.forEach(System.out::println);
	}
	
	@BeforeEach
	void setUp() {
		EntityManagerFactory entityManagerFactory = Persistence.createEntityManagerFactory("JPADemo");
		entityManager = entityManagerFactory.createEntityManager();
		jpaQueryFactory = new JPAQueryFactory(this.entityManager);
	}
	
	@AfterEach
	void tearDown() {
		this.entityManager.close();
	}
}
```



#### QueryDSL使得JPA关联注解可有可无



> 使用了queryDSL, JPA的那些多对多 一对多 多对一注解变得可有可无了
>
> 即使我们把代码改成完全和 mysql 字段上一模一样都可以执行查询



![image-20221112043857425](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120438599.png)



> 就比如: 
>
> 原先 应该是这样
>
> ![image-20221112045020774](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120450910.png) 
>
> 现在变成
>
> ![image-20221112045115582](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120451688.png)



注意看上图Entity属性根本就没有任何的多表关系

```java
@Test
public void test02() throws Exception {
   QUser qUser = QUser.user;
   QRole qRole = QRole.role;
   QUserRole qUserRole = QUserRole.userRole;
   List<Tuple> tupleList = jpaQueryFactory.select(qUser, qRole, qUserRole).from(qUser)
         .join(qUserRole).on(qUserRole.id.uid.eq(qUser.id))
         .join(qRole).on(qRole.id.eq(qUserRole.id.rid))
         .where(qRole.id.eq(2))
         .limit(10)
         .fetch();
   tupleList.forEach(tuple -> {
      User user = tuple.get(qUser);
      Role role = tuple.get(qRole);
      UserRole userRole = tuple.get(qUserRole);
      System.err.println(user);
      System.err.println(role);
      System.err.println(userRole); // UserRole(id=com.zhazha.jpa.entity.UserRoleId@537)
   });
}
```



但上面的查询可以查到数据:



```sql
SELECT
	user0_.id AS id1_2_0_,
	role2_.ID AS id1_1_1_,
	userrole1_.RID AS rid1_3_2_,
	userrole1_.UID AS uid2_3_2_,
	user0_.address AS address2_2_0_,
	user0_.birthday AS birthday3_2_0_,
	user0_.gender AS gender4_2_0_,
	user0_.telephone AS telephon5_2_0_,
	user0_.username AS username6_2_0_,
	role2_.ROLE_DESC AS role_des2_1_1_,
	role2_.ROLE_NAME AS role_nam3_1_1_ 
FROM
	USER user0_
	INNER JOIN user_role userrole1_ ON ( userrole1_.UID = user0_.id )
	INNER JOIN role role2_ ON ( role2_.ID = userrole1_.RID ) 
WHERE
	role2_.ID =2
	LIMIT 10
```

![image-20221112044130705](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211120441860.png)



这样也就不存在 N + 1 问题了


