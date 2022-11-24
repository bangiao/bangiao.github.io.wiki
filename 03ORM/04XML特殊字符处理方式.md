---
title: "04XML特殊字符处理方式"
date: 2022-11-11 10:19:30
categories: "基础"
tags: 
    - XML
    - 踩坑
    - 编码
theme: nico
---


### 1. 问题说明

平时我们在项目文件的配置或者用xml进行数据的存储或传输时，会遇到不能用一些特殊符号的问题，比如我在之前学习c3p0的时候，编辑`c3p0-config.xml`中的`jdbcUrl`属性：`jdbc:mysql://localhost:3306/mydb?characterEncoding=utf8&useSSL=false&serverTimezone=UTC&rewriteBatchedStatements=true&allowPublicKeyRetrieval=true`

严格地讲，在 XML 中仅有字符 "<"和"&" 是非法的。省略号、引号和大于号是合法的。这时，xml有两种解决方案来处理这种问题。

①CDATA

②转义字符

### 2. 方法详解

#### 1. CDATA

CDATA 指的是不应由 XML 解析器进行解析的文本数据，在 XML 元素中，"<" 和 "&" 是非法的。"<" 会产生错误，因为解析器会把该字符解释为新元素的开始。"&" 也会产生错误，因为解析器会把该字符解释为字符实体的开始。某些文本，比如 JavaScript 代码，包含大量 "<" 或 "&" 字符。为了避免错误，可以将脚本代码定义为 CDATA。

- CDATA 部分中的所有内容都会被解析器忽略。
- CDATA 部分由 "<![CDATA[" 开始，由 "]]>" 结束。`<property><![CDATA["&&&&&&<<<<<<<"]]></property>`

这样就会被解析器忽略`&&&&&&<<<<<<<`，不会发生报错。但很明显，这种方法很麻烦。

#### 2. 转义字符

在 XML 中有 5 个预定义的实体引用：

![image-20221111100330168](https://gcore.jsdelivr.net/gh/bangiao/blog_images@main/blog/202211111003247.png)

虽然有些符号合法，但是把它们替换为实体引用不失为一个好的习惯。

[xml文件中的特殊符号（&，<）的使用方法 - Mrzxs999 - 博客园 (cnblogs.com)](https://www.cnblogs.com/zlshtml/p/15209109.html)