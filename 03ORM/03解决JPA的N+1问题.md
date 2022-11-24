---
title: "03解决JPA的N+1问题"
date: 2022-11-11 0:19:34
categories: "ORM"
tags: 
    - JPA
    - ORM
    - 踩坑
    - 查询不到数据
    - 编码
    - 字符集编码
    - mysql
    - N+1问题
    - jackson序列化
theme: nico
---
## 什么是N+1问题？



当使用`@ManyToMany、@ManyToOne、@OneToMany、@OneToOne，@Element`关联关系的时候，查询一的一方，结果`hibernate`会根据`@OneToMany`（等） 查询出多个关联表的数据



比如：

![image-20221111003803164](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110038265.png)



![image-20221111003820990](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110038117.png)

现在我们使用：

![image-20221111003843117](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110038182.png)



查询出来的数据是这样：

![image-20221111004014188](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110040293.png)



我们现在只需要 User 的对象，但Hibernate给了我们 accounts 列表的数据

假设account表对应的数据有 1000_000 条数据，难道也要查出来么？

给了我们 accounts 的数据还不提，最耗费性能的是：

> 示例 sql 查询出来的row太少，换了个条件查询：
>
> ```java
> Page<User> userPage = userRepository.findAllByGender('女', Pageable.ofSize(10));
> ```

![动画](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110203105.gif)

如果是关联查询还好说，可这是多次查询。。。

## 怎么解决N+1问题？



```java
@NamedEntityGraph：在类上，定义 + 指定属性
@EntityGraph：在方法上，指定使用声明的位置
```



![image-20221111005525995](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110055085.png)



```java
@NamedEntityGraph(name = "User_Account", attributeNodes = {@NamedAttributeNode("accounts")})
```



> 或者你也可以认为：
>
> - `@NamedEntityGraph` 是 治感冒的药（还有很多治别的病的药）
> - `name = "User_Account"`：这是该药的名称（该功能的 ID）
> - `attributeNodes = {@NamedAttributeNode("accounts")}`：这是该感冒药功效作用于身体的位置，比如：咽喉



现在我们需要给特定患者服药

这是我们的感冒患者：

![image-20221111010039276](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110100366.png)



给他服药：

![image-20221111010401365](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110104546.png)



可以发现：

![image-20221111020643607](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211110206675.png)



代码被改成关联查询了，虽然还不是最优性能



## jackson序列化导致的N+1问题



在 controller 层，我们返回给前端的数据通常为 json， 这也需要调用到 jackson 进行转换，所以还会出现N + 1 问题



需要解决



```xml
<dependency>
    <groupId>com.fasterxml.jackson.datatype</groupId>
    <artifactId>jackson-datatype-hibernate5</artifactId>
</dependency>
```



```java
@Configuration
public class WebMvcConfig {
    @Bean
    public MappingJackson2HttpMessageConverter mappingJackson2HttpMessageConverter() {
        MappingJackson2HttpMessageConverter converter = new MappingJackson2HttpMessageConverter();
        ObjectMapper mapper = converter.getObjectMapper();
        Hibernate5Module hibernate5Module = new Hibernate5Module();
        mapper.registerModule(hibernate5Module);
        mapper.setDateFormat(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));
        return converter;
    }
}
```

