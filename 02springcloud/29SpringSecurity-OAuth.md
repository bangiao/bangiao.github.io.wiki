---
title: "29SpringSecurity-OAuth认证"
date: 2022-12-06 00:00:29
categories: "springcloud"
tags: 
  - SpringSecurity
  - 源码分析
  - 过滤器
  - 权限
  - OAuth
  - OAuth2
  - OAuth认证
  - 用户
  - 角色
  - 资源
  - 权限
  - github授权认证
  - gitee授权认证
  - 授权服务器
  - 资源服务器
  - JWT
  - redis
---



# 授权服务器和资源服务器

## 项目规划



```sh
127.0.0.1 auth.bangiao.com
127.0.0.1 res.zhazha.com
127.0.0.1 client.haha.com
```



第1个是授权服务器，第2个是资源服务器，第3个是客户端。

三个项目的端口分别为8001, 8002和8003。

## 授权服务器搭建



