# ReconByGen

基于生成的高一致性、高保真 3D 网格重建，仅需稀疏视图即可完成。

## 技术路线

重建类方法（如基于 SfM+MVS 的泊松重建、高斯泼溅）需要大量输入图像和精确的 SfM 位姿，实际中难以获取；同时它们对点云质量和完整性敏感，容易产生几何和渲染伪影。生成类方法（如 Hunyuan3D、TRELLIS）泛化能力强、伪影少，但即便输入多视角图像，也往往无法生成跨视角一致的纹理。

ReconByGen 的目标是在稀疏视图（例如 8 张图像）下实现高一致性三维重建。它结合重建与生成：先用 VGGT 从稀疏输入重建密集点云，提供几何约束；再用 TRELLIS.2 生成无纹理网格，将其与点云对齐并着色；最后用纹理流模型细化着色，保证跨视角一致性。方法在得物电商平台的鞋类数据上进行了验证。

```mermaid
flowchart LR
    IMG["Multi-view Images<br/>(Sparse Views, e.g. 8)"]

    subgraph S1["Stage 1: Reconstruction"]
        VGGT["VGGT"]
        POINTS["Point Cloud"]
    end

    subgraph S2["Stage 2: Shape Generation"]
        SFLOW["Shape Flow"]
        WMESH["White Mesh"]
    end

    subgraph S3["Stage 3: Texture Generation"]
        COLOR["Colored Mesh"]
        TFLOW["Texture Flow"]
    end

    OUT["Final Mesh"]

    IMG --> VGGT
    VGGT --> POINTS
    POINTS --> SFLOW
    SFLOW --> WMESH
    WMESH --> COLOR
    POINTS --> COLOR
    COLOR --> TFLOW
    TFLOW --> OUT
```

## 视频结果

每行从左到右依次为：TRELLIS.2 多图结果、本项目的结果、真实数据（GT）。

<table>
  <tr>
    <td align="center"><img src="assets/1_crop.webp" alt="样本 1：TRELLIS.2 多图结果、本项目结果、真值" width="800"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/2_crop.webp" alt="样本 2：TRELLIS.2 多图结果、本项目结果、真值" width="800"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/3_crop.webp" alt="样本 3：TRELLIS.2 多图结果、本项目结果、真值" width="800"></td>
  </tr>
</table>

## 量化结果

纹理指标（PSNR↑、SSIM↑、LPIPS↓、CLIP↑）与形状指标（MD↓、CD↓、F1-score↑）如下：

| 方法 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | CLIP ↑ | MD ↓ | CD ↓ | F1-score ↑ |
|---|---|---|---|---|---|---|---|
| TRELLIS.2 原始模型（仅 1 张图） | 16.0143 | 0.8548 | 0.2118 | 0.8979 | 3.503e-4 | 3.567e-4 | 0.0072 |
| 8 张图微调 TRELLIS.2 | 23.1931 | 0.8949 | 0.1501 | 0.9539 | 5.108e-5 | 5.558e-5 | 0.0199 |
| **ReconByGen（本文方法）**（8 张图微调） | 24.3072 | 0.9012 | 0.1279 | 0.9796 | 4.246e-5 | 4.692e-5 | 0.0241 |

> 所有数值均为评估日志中的原始数值。

> 算法效果仍在持续优化中，后续结果有望进一步提升。


## 联系方式

Hui Han — [clearhanhui@outlook.com](mailto:clearhanhui@outlook.com)
