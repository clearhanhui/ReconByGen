# ReconByGen

High-consistency, high-fidelity 3D mesh reconstruction by generation from sparse views.

## Approach
Reconstruction‑based methods (e.g., Poisson from SfM+MVS, Gaussian‑splatting) require many input images and accurate SfM poses, which are hard to obtain in practice. They are also sensitive to point cloud quality and completeness, and prone to geometric and rendering artifacts. Generative methods (e.g., Hunyuan3D, TRELLIS) generalize well and produce fewer artifacts, but even with multiple views they often fail to deliver textures that are consistent across viewpoints.

ReconByGen targets high‑consistency 3D reconstruction from sparse views (e.g., 8 images). It combines reconstruction and generation: VGGT first reconstructs a dense point cloud from the sparse inputs to provide geometric constraints; TRELLIS.2 then generates an untextured mesh, which is aligned with the point cloud and colorized; finally, a texture‑flow model refines the colorization to ensure cross‑view consistency. The method is validated on shoe data from Dewu e‑commerce platform.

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

## Video Results

Each row shows, from left to right: TRELLIS.2 trained on multi-images, our method's results, and the ground truth.

<table>
  <tr>
    <td align="center"><img src="assets/1_crop.webp" alt="Sample 1: TRELLIS.2 multi-view training, our results, ground truth" width="800"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/2_crop.webp" alt="Sample 2: TRELLIS.2 multi-view training, our results, ground truth" width="800"></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/3_crop.webp" alt="Sample 3: TRELLIS.2 multi-view training, our results, ground truth" width="800"></td>
  </tr>
</table>

## Quantitative Results

Texture metrics (PSNR, SSIM, LPIPS, CLIP) and shape metrics (MD, CD). Arrows indicate the better direction.

| Method | PSNR ↑ | SSIM ↑ | LPIPS ↓ | CLIP ↑ | MD ↓ | CD ↓ |
|---|---|---|---|---|---|---|
| TRELLIS.2 (original, 1 image) | 16.0143 | 0.8548 | 0.2118 | 0.8979 | 3.503e-4 | 3.567e-4 |
| TRELLIS.2 fine-tuned on 8 images (w/o consistency constraint) | 23.1931 | 0.8949 | 0.1501 | 0.9539 | 5.108e-5 | 5.558e-5 |
| **ReconByGen (Ours)** — point-cloud-guided consistency constraint (8-image fine-tuning) | 24.3072 | 0.9012 | 0.1279 | 0.9796 | 4.246e-5 | 4.692e-5 |

MD and CD are reported as raw evaluation values (lower is better).

> **Note:** The algorithm is still under active optimization, so the results above are expected to improve further.

## Contact

Hui Han — [clearhanhui@outlook.com](mailto:clearhanhui@outlook.com)
