# 雷雨润　Yurun Lei

北京工业大学软件工程本科生。我主要研究图像编辑，也开发近重复图像检索和多模态数据标注工具。

[个人主页](https://leiyurun3-sudo.github.io/)　·　[English](https://leiyurun3-sudo.github.io/?lang=en)　·　[leiyurun3@gmail.com](mailto:leiyurun3@gmail.com)

## 研究

**[文本引导的 Rectified Flow 图像编辑](https://arxiv.org/abs/2612.19179)**　第一作者，ICMIP 2027 已录用

为了在编辑时保留原图细节，我们把 [TraceMemory](https://github.com/leiyurun3-sudo/rf-trace-memory) 的原图特征引导与多步预演结合起来。模型先向前试算几步，估计采样轨迹会怎样偏离原图的参考轨迹，再用这个偏差校正当前状态。

**[Localized, or Just Lighter?](https://github.com/leiyurun3-sudo/localized-or-just-lighter)**　[实验图集](https://github.com/leiyurun3-sudo/localized-or-just-lighter/blob/main/reproduction/Atlas_900_outputs.pdf)

空间掩码既改变校正的位置，也改变校正的强度。在一组实验中，使用默认系数时，均匀校正得到的背景平均更接近原图。我把每一步的实际校正幅度调到一致后，按区域校正的效果反而更好。

## 开源项目

**[visual-retrieval](https://github.com/leiyurun3-sudo/visual-retrieval)**　[检索演示](https://leiyurun3-sudo.github.io/#retrieval) · [批量查询接口](https://github.com/leiyurun3-sudo/visual-retrieval#在本机批量查询)

我实现了两种近重复图像查询。一种只需确认相似度前 *k* 名里有没有图片能通过几何复核，另一种还要找出其中排名最高的那张。两种查询都先用压缩向量计算相似度上界，再按需读取原向量。

**[TDP Studio](https://github.com/leiyurun3-sudo/TDP-Studio)**　[多模态工作台](https://github.com/leiyurun3-sudo/TDP-Studio/blob/main/studio/docs/multimodal.md)

我最初写 TDP Studio 是为了标注网球比赛，用同一次击球来对齐不同机位的视频。后来加入了深度图和惯性数据，现在能从一条标注查回原始画面和对应的传感器读数。[EmbodiedSense](https://github.com/leiyurun3-sudo/EmbodiedSense) 可以独立完成 RGB-D 帧配对和点云生成。
