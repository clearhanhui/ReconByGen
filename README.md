# ReconByGen

**High-consistency, high-fidelity 3D mesh reconstruction by generation from sparse views.**
## Approach

Gaussian-splatting (GS)-based reconstruction needs many images and accurate camera poses, which are hard to acquire, and suffers from poor generalization and visible artifacts. Point-cloud-to-mesh pipelines (e.g., SfM + MVS + Poisson reconstruction) also rely on accurately reconstructed point clouds and are prone to artifacts. Recent image-based 3D flow-matching generative models (e.g., Hunyuan3D, TRELLIS) generalize better, yet even with multiple views they often fail to produce highly consistent textures. Our goal is high-consistency 3D reconstruction from only a few images: the sparse point cloud handles consistency, while TRELLIS.2 handles generalization. The method is validated on shoe data from the Dewu e-commerce platform.

We combine reconstruction with generation: VGGT first reconstructs a dense point cloud from the input views; TRELLIS.2 then generates an untextured white mesh; the white mesh is aligned with the point cloud and colorized; finally, a texture-flow model completes and refines the colorization.

## Video Results

Each row shows the ground-truth video (left) and our reconstruction (right).

<table>
  <tr>
    <th align="center">Ground Truth</th>
    <th align="center">Reconstruction</th>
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

## Quantitative Results

Texture metrics (PSNR, SSIM, LPIPS, CLIP) and shape metrics (MD, CD). Arrows indicate the better direction.

| Method | PSNR ↑ | SSIM ↑ | LPIPS ↓ | CLIP ↑ | MD ↓ | CD ↓ |
|---|---|---|---|---|---|---|
| TRELLIS.2 (original, 1 image) | 16.0143 | 0.1452 | 0.2118 | 0.8979 | 3.503e-4 | 3.567e-4 |
| Fine-tuned on 8 images | 23.1931 | 0.1051 | 0.1501 | 0.9539 | 5.108e-5 | 5.558e-5 |
| Fine-tuned on 8 images + consistency constraint | 24.3072 | 0.0988 | 0.1279 | 0.9796 | 4.246e-5 | 4.692e-5 |

MD and CD are reported as raw evaluation values (lower is better).

> **Note:** The algorithm is still under active optimization, so the results above are expected to improve further.

## Contact

Hui Han — [clearhanhui@outlook.com](mailto:clearhanhui@outlook.com)
