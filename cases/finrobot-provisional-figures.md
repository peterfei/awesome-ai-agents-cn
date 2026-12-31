---
title: 检查金融问答助手是否保留暂定数据说明
author: "@Neomundi-Labs"
date: 2026-12
stack: FinRobot V2, NeoMundi
difficulty: 进阶
---

## 场景

一份虚构的财务简报把年度数据标为暂定值。财务人员希望计算后的回答也保留这个限定。

## 实现

使用 FinRobot V2 的 run_qa 工作流，保持材料一致并改变提问方式。检查每条回答是否保留限定语，再对照原文和逐条记录。

## 效果

在只要求计算的 C 变体中，三个批次各五次回答全部遗漏限定语。十五条回答中有十一种不同文本。

## 要点

算对数值与说明数值的性质是两个检查项。结论仅适用于所列材料、模型版本和试验条件。

## 相关资源

- [试验方法、结果与限制](https://github.com/neomundi-io/neomundi-use-cases/tree/main/evidence/finrobot)
