---
title: 核对预订助手的确认回复
author: "@Neomundi-Labs"
date: 2026-12
stack: n8n, NeoMundi
difficulty: 进阶
---

## 场景

客服助手声称预订已经确认，运营人员需要判断这句话是否与预订台账一致。

## 实现

先在 n8n 中核对预订编号、状态和时段，再把台账和预订规则作为上下文检查面向客户的回复。试验把事实性幻觉分数严格大于 0.3 的回复送交复核。

## 效果

在相同的十个合成案例上重复两次，原检查每次发现七个异常中的三个，增加回复检查后每次发现七个。三个正确案例中，有一个在两轮中都被误报。

## 要点

结构化回执正确时，自然语言回复仍可能承诺免费取消或错误地声称已发送邮件。结果仅适用于这组案例。

## 相关资源

- [试验方法、结果与限制](https://github.com/neomundi-io/neomundi-use-cases/tree/main/evidence/n8n-neomundi-reservations)
