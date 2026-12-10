# 浒苔—铜藻多光谱影像与丰度数据集

本数据集面向浒苔与铜藻藻华监测、像元级丰度反演和光谱解混研究，包含 825 幅 64×64、11 波段多光谱影像，其中浒苔 359 幅、铜藻 466 幅。每幅影像包含 float32 反射率数据，空间分辨率为 10 m，采用 EPSG:32651 坐标系。

数据集同时提供由 DVI 高低分位像元构建的藻体与背景海水端元光谱对，以及约 338 万个有效像元的光谱、FAI、类别、空间位置和 [0, 1] 范围的相对丰度伪标签。

## 数据下载

[下载完整数据集 data.zip](https://github.com/QWEQR111/sargassum-ulva-dataset/releases/latest/download/data.zip)

- 文件大小：201,407,606 字节（约 201 MB）
- SHA-256：`27f708a4b7651de4a9b0c0790a789830e4161a989915e979ccdf652d3606877a`
- 发布版本：[v1.0.0](https://github.com/QWEQR111/sargassum-ulva-dataset/releases/tag/v1.0.0)

## 说明

丰度标签由 FAI 归一化生成，属于相对丰度伪标签，并非实测地面真值；数据未额外应用云和陆地掩膜。