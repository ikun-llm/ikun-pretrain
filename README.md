<p align="center"><img src="https://raw.githubusercontent.com/ikun-llm/.github/main/profile/logo.png" width="120" /></p>
<h2 align="center">ikun-pretrain</h2>
<p align="center"><b>从零开始的练习生</b><br/><sub>Level 1 | 基础篇</sub></p>

---

> 大家好，我是参数量两千五百万的个人练习生，从零开始练习语言建模。

## 你将学到

- 什么是语言模型预训练（Next Token Prediction）
- 数据格式 (jsonl)、清洗、去重
- Cosine Learning Rate Schedule 的原理
- 混合精度训练 (AMP) + 梯度累积
- 预训练 vs SFT 的本质区别
- 从零训练一个能"说话"的模型

## 核心代码

基于 [MiniMind](https://github.com/jingyaogong/minimind) 的 `trainer/train_pretrain.py`

```bash
cd trainer && python train_pretrain.py \
    --epochs 2 --batch_size 32 --learning_rate 5e-4 \
    --hidden_size 512 --data_path ../dataset/pretrain_hq.jsonl
```

## 关键概念

| 概念 | 说明 |
|------|------|
| CLM | Causal Language Modeling，预测下一个 token |
| Loss | Cross Entropy，衡量预测和真实 token 的差距 |
| Cosine LR | 学习率从高到低余弦衰减，训练更稳定 |
| Gradient Accumulation | 小 batch 模拟大 batch，省显存 |
| AMP | 混合精度，float16 加速训练 |

## 预训练 vs SFT

```
预训练: "给它一堆书让它自学" → 学会语言
SFT:   "给它对话样本让它学" → 学会聊天

预训练的数据: {"text": "中国是世界上人口最多的国家..."}
SFT的数据:   {"conversations": [{"role":"user",...}, {"role":"assistant",...}]}
```

## 系列导航

| Level | Repo | 学什么 |
|-------|------|--------|
| 1 | [ikun-tokenizer](https://github.com/ikun-llm/ikun-tokenizer) | 分词器原理 |
| **1** | **ikun-pretrain** <-- 你在这里 | 从零预训练 |
| 1 | [ikun-2.5B](https://github.com/ikun-llm/ikun-2.5B) | SFT + LoRA 微调 |
| 2 | [ikun-DPO](https://github.com/ikun-llm/ikun-DPO) | 偏好对齐 |
| 2 | [ikun-GRPO](https://github.com/ikun-llm/ikun-GRPO) | 强化学习 |
| 2 | [ikun-Reason](https://github.com/ikun-llm/ikun-Reason) | 推理模型 |
| 3 | [ikun-MoE](https://github.com/ikun-llm/ikun-MoE) | 混合专家 |
| 3 | [ikun-Distill](https://github.com/ikun-llm/ikun-Distill) | 知识蒸馏 |
| 3 | [ikun-V](https://github.com/ikun-llm/ikun-V) | 多模态 |
| 4 | [ikun-deploy](https://github.com/ikun-llm/ikun-deploy) | 部署 |
