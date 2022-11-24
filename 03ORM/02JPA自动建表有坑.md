---
title: "02JPA自动建表有坑"
date: 2022-11-11 0:09:34
categories: "ORM"
tags: 
    - JPA
    - ORM
    - 踩坑
    - 查询不到数据
    - 编码
    - 字符集编码
    - mysql
    - 事务
theme: nico
---
# JPA查询不到数据的坑

## 编码格式坑

有时候`JPA`自动建表的字符集编码不对，导致中文条件明明放到`navicat`查询可以查到数据，在项目中却又无法查询



查看`DDL`：

```sql
CREATE TABLE `account` (
  `ID` int NOT NULL COMMENT '编号',
  `UID` int DEFAULT NULL COMMENT '用户编号',
  `MONEY` double DEFAULT NULL COMMENT '金额',
  PRIMARY KEY (`ID`),
  KEY `FK_Reference_8` (`UID`),
  CONSTRAINT `FKtjvpeqb8ep4ymri3fi58hmaqa` FOREIGN KEY (`UID`) REFERENCES `user` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3;
```



发现是 `utf8mb3`



### 解决方案



1. 修改`mysql`的 `my.ini`配置

```ini
[client]
default-character-set=utf8mb4
[mysql]
default-character-set=utf8mb4
[mysqld]
port = 3306
basedir=D:\programs\env\mysql-8.0.28-winx64
datadir=D:\programs\env\mysql-8.0.28-winx64\data
max_connections=200
character-set-client-handshake = FALSE 
character-set-server=utf8mb4 
collation-server=utf8mb4_unicode_ci 
init_connect='SET NAMES utf8mb4'
default-storage-engine=INNODB
default-time_zone='+8:00'
sql_mode='STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION'
default_authentication_plugin=mysql_native_password
```



重启`mysql`



```sql
SHOW VARIABLES WHERE Variable_name LIKE 'character_set_%' OR Variable_name LIKE 'collation%';
```

![image-20221111000859640](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110008795.png)



2. 将已经建好的数据库、表和列转换成`utf8mb4,utf8mb4_unicode_ci`



更改数据库编码：

```sql
ALTER DATABASE database_name CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

更改表编码：

```sql
ALTER TABLE table_name CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

更改列编码：

```sql
ALTER TABLE table_name CHANGE column_name column_name VARCHAR( 36 ) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL
```



3. 在`JPA`建表时设置表的编码和排序规则



4. 重写`MySQL8InnoDBDialect#getTableTypeString()`

```java
public class MySQL8InnoDBDialectUtf8mb4 extends MySQL8InnoDBDialect {
    @Override
    public String getTableTypeString() {
        return "ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE utf8mb4_unicode_ci";
    }
}
```

5. 配置`hibernate.dialect`

```yaml
spring:
  jpa:
    properties:
      hibernate:
        dialect: com.你的包名.MySQL8InnoDBDialectUtf8mb4
```



6. 设置连接初始化`SQL`



> 配置`Druid`连接池,如果为其他连接池,设置对应的`connectionInitSqls`即可



```java
@Configuration
public class DruidConfig {
    @Value("${spring.datasource.druid.connection-init-sqls")
    private List<String> connectionInitSqls;

    @Bean
    public DruidDataSource dataSource() {
        DruidDataSource dataSource = new DruidDataSource();
        dataSource.setConnectionInitSqls(connectionInitSqls);
        return dataSource;
    }
}
```



`application.yml`



```yaml
spring:
  datasource:
    druid:
      connection-init-sqls: ["SET NAMES utf8mb4 COLLATE utf8mb4_unicode_ci"]
```



> `mysql.url`还是需要设置`characterEncoding=utf8`不然会出现中文乱码



## 测试用例需要事务注解的坑



如果你的测试用例没有加上`@Transactional`注解，则会导致你搜索不到数据的问题



> 在执行`springDataJpa`中使用`sql`完成更新，删除操作时，需要手动添加事务的支持 必须的；因为默认会执行结束后，回滚事务。



```java
@Resource
private UserRepository userRepository;

@Test
@Transactional
public void test03() throws Exception {
User user = userRepository.findUserByTelephone("21-9022-9458");
System.err.println(JSONUtil.toJsonStr(user));
}

@Test
@Transactional
public void test02() throws Exception {
List<User> userList = userRepository.findAllByGender('F');
System.err.println(JSONUtil.toJsonStr(userList));
}

@Test
@Transactional
public void test01() throws Exception {
List<User> userList = userRepository.findAll();
System.err.println(JSONUtil.toJsonStr(userList));
}
```



加上去就能搜索到了