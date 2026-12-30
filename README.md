# 雷雨润　Yurun Lei

北京工业大学软件工程本科生。我做图像检索、图像编辑和多模态评测，目前在找北京线下或远程实习。

[个人主页](https://leiyurun3-sudo.github.io/)　·　[English](https://leiyurun3-sudo.github.io/?lang=en)　·　[leiyurun3@gmail.com](mailto:leiyurun3@gmail.com)

## 从一张局部图找回原图

从《神奈川冲浪里》裁一块题签，检索能找回同一张印本。换成浪尖，原图依旧排在第一，却没能通过后面的图像复核。我把这次查询做成了[可以切换局部的演示](https://leiyurun3-sudo.github.io/#retrieval)。

[visual-retrieval](https://github.com/leiyurun3-sudo/visual-retrieval) 里有图片建库、特征匹配与几何复核的代码，也可以比较 Faiss 索引和向量量化对候选名单、最终判断的影响。

## 在做的工具

[TDP Studio](https://github.com/leiyurun3-sudo/TDP-Studio) 将不同机位的视频、深度图和惯性测量放在同一时间轴上，方便逐帧检查、筛选与标注。[EmbodiedSense](https://github.com/leiyurun3-sudo/EmbodiedSense) 可以单独用作 RGB-D 处理库。

[小核桃](https://leiyurun3-sudo.github.io/Hetao/) 是一个可以直接打开的学习工作台。试着关闭校园步行图上的一条路，看看推荐路线会怎样变化。[查看源码](https://github.com/leiyurun3-sudo/Hetao)

## 图像编辑研究

[Reference key and value guidance for rectified flow image editing with latent look ahead](https://arxiv.org/abs/2612.19179)

第一作者，ICMIP 2027 已录用。研究如何在执行文本指令时保留原图细节。

[Localized, or Just Lighter?](https://github.com/leiyurun3-sudo/localized-or-just-lighter)　·　[TraceMemory](https://github.com/leiyurun3-sudo/rf-trace-memory)

在后续实验里，我把校正发生的位置和校正强度分开，追踪背景变化更小的原因。
