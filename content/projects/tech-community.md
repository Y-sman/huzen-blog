---
title: "技术派社区"
date: 2024-09-01
draft: false
description: "前后端分离的技术内容分享与交流平台"
tags: ["Java", "Spring Boot", "Redis", "RabbitMQ", "Elasticsearch"]
weight: 3
---

## 项目简介

技术派是一个前后端分离的、面向互联网开发者的技术内容分享与交流平台，包括前端PC和管理后台，通过文章、教程、AI助手等产品和服务，旨在打造一个激发开发者创作灵感的技术社区。

## 技术栈

Spring Boot、MyBatis-Plus、MySQL、Redis、RabbitMQ、Elasticsearch

## 核心技术

- **扫码登录** — 验证码 + 公众号扫码回调实现自动登录
- **消息异步** — RabbitMQ 处理评论、点赞、收藏消息，提升系统效率
- **缓存优化** — 自旋锁防缓存击穿，Caffeine + Redis 多级缓存，单节点 QPS 提升至 3000+
- **轻量级白名单** — Redis Set 实现作者白名单，提升发布体验
- **链路追踪** — AOP + TraceID 记录接口访问日志，实现全链路监控
