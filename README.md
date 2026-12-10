# 浒苔—铜藻多光谱影像与丰度数据集

本数据集面向浒苔与铜藻藻华监测、像元级丰度反演及混合像元分解研究，包含两个配套子数据集：

1. **多光谱影像与端元光谱数据集**：825 幅地理参考影像切片，其中浒苔 359 幅、铜藻 466 幅。每幅影像为 64×64 像元、11 个波段、float32 反射率数据，空间分辨率为 10 m，采用 EPSG:32651 坐标系。每个样本还提供由 DVI 高、低分位像元构建的藻体与背景海水端元光谱对。
2. **像元级光谱与丰度数据集**：包含约 338 万个有效像元的光谱、FAI、类别和空间位置，以及 [0, 1] 范围的相对丰度伪标签和对应的 GeoTIFF 丰度图。

数据可用于藻种识别、藻华覆盖度估计、端元提取、光谱解混和遥感模型跨场景评估。

> A georeferenced multispectral dataset of Sargassum and Ulva with algae–seawater endmember pairs and pixel-level relative-abundance pseudo-labels for algal bloom detection, abundance estimation, and spectral unmixing.

## 数据下载

[下载完整数据集 data.zip](https://github.com/QWEQR111/sargassum-ulva-dataset/releases/latest/download/data.zip)

- 文件大小：201,407,606 字节（约 201 MB）
- SHA-256：`27f708a4b7651de4a9b0c0790a789830e4161a989915e979ccdf652d3606877a`
- 发布版本：[v1.0.0](https://github.com/QWEQR111/sargassum-ulva-dataset/releases/tag/v1.0.0)

## 数据采集与来源

- **时间标识**：浒苔数据文件名对应 2019-05-23；铜藻数据文件名对应 2021-06-02。
- **空间范围**：根据全部影像切片的几何坐标计算，浒苔样本覆盖经度约 123.956°–125.148°E、纬度约 30.630°–32.279°N；铜藻样本覆盖经度约 120.613°–121.747°E、纬度约 34.750°–35.701°N。该范围为样本切片的合并范围，不代表连续覆盖区域。
- **波段信息**：11 个波段按 Sentinel-2 的波段命名顺序组织，包含 B1、B2、B3、B4、B5、B6、B7、B8、B8A、B11 和 B12；元数据记录了 B4、B8、B11 的中心波长。
- **来源说明**：现有元数据仅记录波段命名和中心波长，尚未确认具体卫星平台、原始产品编号或数据提供机构。使用或进一步发布前，应补充并核实这些来源信息。

## 标注说明

丰度标签由 FAI 归一化生成，属于相对丰度伪标签，并非实测地面真值；数据未额外应用云和陆地掩膜。因此，该标签适合算法研究和方法比较，不应直接作为定量监测或业务决策中的实测丰度使用。

## 引用方式

若本研究或代码使用了本数据集，请引用：

```bibtex
@dataset{qweqr111_sargassum_ulva_2026,
  author       = {QWEQR111},
  title        = {浒苔—铜藻多光谱影像与丰度数据集},
  year         = {2026},
  publisher    = {GitHub},
  version      = {v1.0.0},
  url          = {https://github.com/QWEQR111/sargassum-ulva-dataset},
  note         = {Data available at https://github.com/QWEQR111/sargassum-ulva-dataset/releases/tag/v1.0.0}
}
```

## 许可证

本数据集采用 [Creative Commons Attribution 4.0 International（CC BY 4.0）](LICENSE) 许可证。使用者可以复制、再分发、修改和基于本数据集开展商业用途，但必须按照许可证要求注明来源、提供许可证链接并说明是否进行了修改。