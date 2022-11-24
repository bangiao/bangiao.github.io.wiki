---
title: "008限流与熔断理论部分（五）——sentinel(二)"
date: 2022-11-07 01:44:53
categories: "springcloud"
tags: 
    - 服务限流
    - 服务熔断
    - sentinel
    - 服务隔离
    - 服务降级
theme: nico
---
# feign整合sentinel
大体步骤：

1. 开启feign的sentinel功能
2. 确实失败后的降级规则，有两种方案
   1. FallbackClass，无法对远程调用的异常做处理
   2. FallbackFactory，可以对远程调用异常进行处理

首先实现`FallbackFactory`
