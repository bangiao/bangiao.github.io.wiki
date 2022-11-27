---
title: "18SpringSecurity-会话管理"
date: 2022-11-25 15:51:17
categories: "springcloud"
tags: 
    - SpringSecurity
    - 认证
    - 登录
    - 源码分析
    - 过滤器
    - 会话管理
---



# `SpringSecurity`会话管理

## 什么是会话?



当用户通过浏览器登录成功后, 用户和系统之间便会保持一个会话(用户端会存储一个叫`sessionId`的属性), 通过这个会话, 系统可以确定出访问用户的身份.

> 用户端借助`sessionId`去访问服务端, 根据服务端去查找相应的`session`会话相关信息, 以找到相应的用户身份

`SpringSecuity`和会话相关的功能由`SessionManagementFilter`和`SessionAuthenticationStrategy`接口的组合来处理, 过滤器委托该策略接口对会话进行处理, 比较典型的用法有防止会话固定攻击, 配置会话并发数等



## 会话并发管理





