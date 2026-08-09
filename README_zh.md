# ReconByGen

**基于生成的高一致性、高保真 3D 网格重建，仅需稀疏视图即可完成。**

## 技术路线

基于高斯泼溅（GS）的重建需要大量图像和精确位姿，数据难以获取、泛化性差且易产生伪影；SfM+MVS+泊松重建等点云转网格路线同样依赖精确点云，泊松重建也易有伪影、难泛化。基于图像的 3D flow matching 生成方法（如 Hunyuan3D、TRELLIS）虽泛化更强，但即便给定多张图，仍难以生成高一致纹理。我们的目标是用少量图像实现高一致的 3D 重建——用稀疏点云解决一致性问题，用 TRELLIS.2 解决泛化性问题。该方法已在得物电商平台的鞋类数据上得到验证。

技术方案上，我们将重建与生成相结合：先用 VGGT 从输入视图重建稠密点云；再由 TRELLIS.2 生成白模；然后将白模与点云对齐并上色；最后由 texture flow 模型补全并细化上色。

## 视频结果

每行左侧为真实数据（GT），右侧为重建结果。

<table>
  <tr>
    <th align="center">真实数据（GT）</th>
    <th align="center">重建结果</th>
  </tr>
  <tr>
    <td align="center"><video src="assets/1_gt.mp4" style="width:100%; max-width:440px" controls muted playsinline></video></td>
    <td align="center"><video src="assets/1_recon.mp4" style="width:100%; max-width:440px" controls muted playsinline></video></td>
  </tr>
  <tr>
    <td align="center"><video src="assets/2_gt.mp4" style="width:100%; max-width:440px" controls muted playsinline></video></td>
    <td align="center"><video src="assets/2_recon.mp4" style="width:100%; max-width:440px" controls muted playsinline></video></td>
  </tr>
  <tr>
    <td align="center"><video src="assets/3_gt.mp4" style="width:100%; max-width:440px" controls muted playsinline></video></td>
    <td align="center"><video src="assets/3_recon.mp4" style="width:100%; max-width:440px" controls muted playsinline></video></td>
  </tr>
</table>

## 量化结果

纹理指标（PSNR↑、SSIM↑、LPIPS↓、CLIP↑）与形状指标（MD↓、CD↓）如下：

| 方法 | PSNR ↑ | SSIM ↑ | LPIPS ↓ | CLIP ↑ | MD ↓ | CD ↓ |
|---|---|---|---|---|---|---|
| TRELLIS.2 原始模型（仅 1 张图） | 16.0143 | 0.1452 | 0.2118 | 0.8979 | 3.503e-4 | 3.567e-4 |
| 8 张图直接微调 | 23.1931 | 0.1051 | 0.1501 | 0.9539 | 5.108e-5 | 5.558e-5 |
| 8 张图 + 一致性约束微调 | 24.3072 | 0.0988 | 0.1279 | 0.9796 | 4.246e-5 | 4.692e-5 |

MD 与 CD 为评估日志中的原始数值（越低越好）。

> **注：**算法效果仍在持续优化中，后续结果有望进一步提升。

## 联系方式

Hui Han — [clearhanhui@outlook.com](mailto:clearhanhui@outlook.com)
