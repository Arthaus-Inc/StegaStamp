# High-Resolution Support for Large Format Printing

## Executive Summary

The current StegaStamp implementation is hardcoded for 400×400 pixel output, which is insufficient for professional large format printing (16"×20" and beyond). This document outlines the architectural constraints and presents three solution approaches with implementation details.

---

## Current Architecture Constraints

### The 400×400 Bottleneck

The encoder architecture has a fixed relationship between secret embedding and image size:

```
Secret (100 bits)
      │
      ▼
Dense(7500) ──► Reshape(50, 50, 3) ──► UpSample(8×) ──► 400×400×3
      │              │                       │              │
   7500 params    50×50×3=7500           50×8=400      Output size
```

**Key constraint**: `secret_spatial_size × upsample_factor = output_size`

Currently: `50 × 8 = 400`

### All Hardcoded Locations

| File | Line | Code | Purpose |
|------|------|------|---------|
| `models.py` | 14 | `Dense(7500, ...)` | Secret to spatial mapping |
| `models.py` | 38 | `Reshape((50, 50, 3))` | Spatial secret grid |
| `models.py` | 39 | `UpSampling2D(size=(8,8))` | Match image size |
| `models.py` | 159 | `tf.reshape(..., [-1,400,400,3])` | JPEG simulation |
| `train.py` | 22, 95-96 | `size=(400,400)` | Training image size |
| `encode_image.py` | 46-47 | `width = 400; height = 400` | Encoding size |
| `decode_image.py` | 44 | `ImageOps.fit(image,(400, 400))` | Decoding size |
| `detector.py` | 145, 148 | `[[0,0],[399,0],...]`, `(400,400)` | Warp destination |

---

## Resolution Requirements

### Target Print Sizes

| Print Size | Resolution @ 300 DPI | Resolution @ 150 DPI | Megapixels |
|------------|---------------------|---------------------|------------|
| 8" × 10" | 2400 × 3000 | 1200 × 1500 | 7.2 / 1.8 |
| 11" × 14" | 3300 × 4200 | 1650 × 2100 | 13.9 / 3.5 |
| 16" × 20" | 4800 × 6000 | 2400 × 3000 | 28.8 / 7.2 |
| 24" × 36" | 7200 × 10800 | 3600 × 5400 | 77.8 / 19.4 |
| 40" × 60" | 12000 × 18000 | 6000 × 9000 | 216 / 54 |

**Note**: For viewing distances > 3 feet, 150 DPI is often acceptable.

---

## Solution Approaches

### Approach 1: Increased Native Resolution (Recommended for ≤24×36")

Retrain the model at a higher base resolution.

#### Configuration Options

| Target Size | Secret Grid | Upsample | Output | Dense Params | Memory |
|-------------|-------------|----------|--------|--------------|--------|
| 800×800 | 50×50×3 | 16× | 800 | 7,500 | ~2× |
| 1024×1024 | 64×64×3 | 16× | 1024 | 12,288 | ~3× |
| 1600×1600 | 100×100×3 | 16× | 1600 | 30,000 | ~6× |
| 2048×2048 | 128×128×3 | 16× | 2048 | 49,152 | ~10× |

#### Implementation Changes

```python
# config.py (new file)
@dataclass
class ModelConfig:
    image_size: int = 2048          # Target: 2048×2048
    secret_size: int = 100          # Keep 100 bits
    secret_grid: int = 128          # 128×128×3 = 49,152
    upsample_factor: int = 16       # 128 × 16 = 2048

    @property
    def secret_dense_size(self) -> int:
        return self.secret_grid ** 2 * 3  # 49,152
```

```python
# models.py - Modified Encoder
class StegaStampEncoder(Layer):
    def __init__(self, config: ModelConfig):
        super().__init__()
        self.config = config
        self.secret_dense = Dense(
            config.secret_dense_size,
            activation='relu',
            kernel_initializer='he_normal'
        )
        # ... rest of layers

    def call(self, inputs):
        secret, image = inputs
        secret = self.secret_dense(secret)
        secret = Reshape((
            self.config.secret_grid,
            self.config.secret_grid,
            3
        ))(secret)
        secret_enlarged = UpSampling2D(
            size=(self.config.upsample_factor, self.config.upsample_factor)
        )(secret)
        # ...
```

#### Pros/Cons

| Pros | Cons |
|------|------|
| Clean, single-stamp solution | Requires full retraining |
| Consistent quality across image | Higher GPU memory for training |
| Simpler detection pipeline | Longer training time |
| Better perceptual quality | New pretrained models needed |

#### For 16"×20" @ 150 DPI

- Required: 2400×3000 pixels
- Solution: Train at 2048×2048 (square), upscale to 2400×3000
- Effective DPI: ~128-170 DPI (acceptable for large prints)

---

### Approach 2: Tiled Multi-Stamp (Recommended for 24×36"+)

Embed multiple stamps across the image in a grid pattern.

#### Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Large Format Image (4800×6000)                  │
├─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬────────┤
│ Stamp   │ Stamp   │ Stamp   │ Stamp   │ Stamp   │ Stamp   │ ...    │
│ (0,0)   │ (0,1)   │ (0,2)   │ (0,3)   │ (0,4)   │ (0,5)   │        │
│ 800×800 │ 800×800 │ 800×800 │ 800×800 │ 800×800 │ 800×800 │        │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼────────┤
│ Stamp   │ Stamp   │ Stamp   │ Stamp   │ Stamp   │ Stamp   │ ...    │
│ (1,0)   │ (1,1)   │ (1,2)   │ (1,3)   │ (1,4)   │ (1,5)   │        │
├─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼────────┤
│   ...   │   ...   │   ...   │   ...   │   ...   │   ...   │  ...   │
└─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴────────┘

Each tile encodes the SAME secret → redundancy for robustness
OR different secrets → higher total data capacity
```

#### Implementation

```python
# tiled_encoder.py
class TiledStegaStampEncoder:
    def __init__(
        self,
        base_model_path: str,
        tile_size: int = 800,
        overlap: int = 50,  # Overlap for seamless blending
    ):
        self.tile_size = tile_size
        self.overlap = overlap
        self.model = load_model(base_model_path)

    def encode(
        self,
        image: np.ndarray,  # Full resolution image
        secret: str,
        blend_mode: str = "feather"  # or "poisson", "none"
    ) -> np.ndarray:
        h, w = image.shape[:2]

        # Calculate tile grid
        tiles_y = math.ceil(h / (self.tile_size - self.overlap))
        tiles_x = math.ceil(w / (self.tile_size - self.overlap))

        encoded = np.zeros_like(image, dtype=np.float32)
        weight_map = np.zeros((h, w), dtype=np.float32)

        for ty in range(tiles_y):
            for tx in range(tiles_x):
                # Extract tile
                y0 = ty * (self.tile_size - self.overlap)
                x0 = tx * (self.tile_size - self.overlap)
                y1 = min(y0 + self.tile_size, h)
                x1 = min(x0 + self.tile_size, w)

                tile = image[y0:y1, x0:x1]
                tile_resized = cv2.resize(tile, (400, 400))

                # Encode
                encoded_tile = self.model.encode(tile_resized, secret)
                encoded_tile = cv2.resize(encoded_tile, (x1-x0, y1-y0))

                # Blend with feathering
                mask = self._create_feather_mask(y1-y0, x1-x0)
                encoded[y0:y1, x0:x1] += encoded_tile * mask[..., None]
                weight_map[y0:y1, x0:x1] += mask

        # Normalize by weights
        encoded = encoded / weight_map[..., None]
        return encoded

    def _create_feather_mask(self, h: int, w: int) -> np.ndarray:
        """Create feathered edge mask for seamless blending."""
        mask = np.ones((h, w), dtype=np.float32)
        feather = self.overlap

        # Feather edges
        for i in range(feather):
            alpha = i / feather
            mask[i, :] *= alpha
            mask[-(i+1), :] *= alpha
            mask[:, i] *= alpha
            mask[:, -(i+1)] *= alpha

        return mask
```

#### Pros/Cons

| Pros | Cons |
|------|------|
| Works with existing 400×400 model | Tile boundaries may be visible |
| Unlimited resolution support | Requires careful blending |
| Redundancy = robustness | More complex detection |
| Can use pretrained weights | Partial stamp = partial decode |

---

### Approach 3: Fully Convolutional Architecture (Future-Proof)

Redesign the encoder to be fully convolutional, accepting any input size.

#### Architecture Concept

```python
class FullyConvolutionalEncoder(nn.Module):
    """
    Resolution-independent encoder using adaptive pooling
    and learned upsampling.
    """
    def __init__(self, secret_size: int = 100):
        super().__init__()

        # Secret embedding - learns spatial features
        self.secret_encoder = nn.Sequential(
            nn.Linear(secret_size, 256),
            nn.ReLU(),
            nn.Linear(256, 512),
            nn.ReLU(),
        )

        # Adaptive secret injection via FiLM conditioning
        self.film_generator = nn.Linear(512, 64 * 2)  # gamma, beta

        # Fully convolutional U-Net (no fixed spatial dims)
        self.encoder = nn.Sequential(
            ConvBlock(3, 32, stride=2),   # /2
            ConvBlock(32, 64, stride=2),  # /4
            ConvBlock(64, 128, stride=2), # /8
            ConvBlock(128, 256, stride=2),# /16
        )

        self.decoder = nn.Sequential(
            UpBlock(256 + 64, 128),  # FiLM-conditioned
            UpBlock(128, 64),
            UpBlock(64, 32),
            UpBlock(32, 32),
            nn.Conv2d(32, 3, 1),  # Residual output
        )

    def forward(self, image: Tensor, secret: Tensor) -> Tensor:
        # Works with ANY input resolution
        b, c, h, w = image.shape

        # Encode secret to conditioning vector
        secret_features = self.secret_encoder(secret)  # [B, 512]
        gamma, beta = self.film_generator(secret_features).chunk(2, dim=1)

        # Encode image (fully convolutional)
        features = self.encoder(image)

        # Apply FiLM conditioning
        features = gamma.view(b, -1, 1, 1) * features + beta.view(b, -1, 1, 1)

        # Decode to residual (fully convolutional)
        residual = self.decoder(features)

        return image + residual
```

#### Pros/Cons

| Pros | Cons |
|------|------|
| Any resolution at inference | Significant R&D effort |
| No tiling artifacts | Novel architecture, unproven |
| Single forward pass | May need larger training set |
| Future-proof | Training at multiple scales |

---

## Recommended Implementation Path

### Phase 1: Quick Win with Tiling (1-2 weeks)

Use existing pretrained model with tiled approach for immediate large format support.

```bash
# Immediate capability
python encode_tiled.py \
    --model saved_models/stegastamp_pretrained \
    --image large_photo.jpg \          # Any resolution
    --output encoded_large.png \
    --tile_size 800 \                   # Upscale 400→800 per tile
    --overlap 100 \
    --secret "Hello"
```

### Phase 2: Retrain at Higher Resolution (2-4 weeks)

Train a new model at 1024×1024 or 2048×2048 for better quality.

```yaml
# config/highres.yaml
model:
  image_size: 2048
  secret_size: 100
  secret_grid: 128      # 128×128×3
  upsample_factor: 16   # 128×16 = 2048

training:
  batch_size: 2         # Reduced for memory
  gradient_accumulation: 4
  mixed_precision: true  # Essential for 2048×2048
```

### Phase 3: Fully Convolutional (Future)

Long-term solution for arbitrary resolution support.

---

## Memory and Compute Requirements

### Training Memory Estimates

| Resolution | Batch Size | Approximate VRAM |
|------------|------------|------------------|
| 400×400 | 4 | ~8 GB |
| 800×800 | 4 | ~16 GB |
| 1024×1024 | 2 | ~20 GB |
| 2048×2048 | 1 | ~32 GB |
| 2048×2048 + mixed precision | 2 | ~24 GB |

### Inference Time Estimates

| Resolution | Single Image | Tiled (800px tiles) |
|------------|--------------|---------------------|
| 400×400 | ~50ms | N/A |
| 2048×2048 | ~200ms | ~150ms (9 tiles) |
| 4800×6000 | N/A | ~500ms (48 tiles) |

---

## Detection Considerations

### For Higher Resolution Models

The detector needs updates to handle higher resolution stamps:

```python
# detector.py modifications
DETECTOR_INPUT_SIZE = 2048  # Up from 1024
WARP_OUTPUT_SIZE = 2048     # Match model training size
MIN_CONTOUR_AREA = 4000     # Scale with resolution
```

### For Tiled Approach

The detector can find individual tiles, or a new "meta-detector" can identify the full tiled region:

```python
class TiledDetector:
    def detect(self, frame: np.ndarray) -> List[TileRegion]:
        # Find all individual stamps
        stamps = self.base_detector.detect(frame)

        # Cluster nearby stamps into tile groups
        groups = self.cluster_stamps(stamps)

        # For each group, verify shared secret
        for group in groups:
            secrets = [self.decode(s) for s in group]
            if self.verify_consensus(secrets):
                yield TileGroup(group, secrets[0])
```

---

## Implementation Checklist

### Immediate (Tiling)
- [ ] Create `tiled_encoder.py` with seamless blending
- [ ] Create `tiled_decoder.py` for tile-aware detection
- [ ] Add CLI support for large images
- [ ] Test with various print sizes
- [ ] Validate print → photo → decode workflow

### Short-term (High-Res Retraining)
- [ ] Create configurable architecture (`config/` system)
- [ ] Modify `models.py` to accept config
- [ ] Set up training infrastructure with mixed precision
- [ ] Train 1024×1024 model
- [ ] Train 2048×2048 model
- [ ] Update pretrained model distribution

### Long-term (Fully Convolutional)
- [ ] Research FiLM/HyperNetwork conditioning approaches
- [ ] Prototype fully convolutional encoder
- [ ] Multi-scale training strategy
- [ ] Benchmark vs. fixed-resolution approaches

---

## Appendix: Quick Tiling Implementation

Here's a minimal tiling solution that works today with the existing model:

```python
#!/usr/bin/env python3
"""
Quick tiling solution for large format printing.
Works with existing 400×400 pretrained model.
"""

import numpy as np
from PIL import Image
import cv2

def encode_large_image(
    model,
    image_path: str,
    secret: str,
    output_path: str,
    tile_size: int = 800,
    model_size: int = 400,
):
    """
    Encode a large image by tiling.

    Args:
        model: Loaded StegaStamp encoder
        image_path: Path to high-resolution input image
        secret: Message to encode
        output_path: Path for output image
        tile_size: Size of each tile in output (will be downscaled to model_size)
        model_size: Native model resolution (400 for pretrained)
    """
    # Load full resolution image
    image = np.array(Image.open(image_path).convert("RGB"))
    h, w = image.shape[:2]

    # Pad to tile multiple
    pad_h = (tile_size - h % tile_size) % tile_size
    pad_w = (tile_size - w % tile_size) % tile_size
    image_padded = np.pad(image, ((0, pad_h), (0, pad_w), (0, 0)), mode='reflect')

    h_padded, w_padded = image_padded.shape[:2]
    tiles_y, tiles_x = h_padded // tile_size, w_padded // tile_size

    # Process each tile
    encoded = np.zeros_like(image_padded, dtype=np.float32)

    for ty in range(tiles_y):
        for tx in range(tiles_x):
            y0, y1 = ty * tile_size, (ty + 1) * tile_size
            x0, x1 = tx * tile_size, (tx + 1) * tile_size

            # Extract and resize tile
            tile = image_padded[y0:y1, x0:x1]
            tile_small = cv2.resize(tile, (model_size, model_size))

            # Encode at model resolution
            tile_encoded = model.encode(tile_small, secret)

            # Upscale back
            tile_large = cv2.resize(tile_encoded, (tile_size, tile_size))
            encoded[y0:y1, x0:x1] = tile_large

    # Remove padding and save
    encoded = encoded[:h, :w]
    Image.fromarray((encoded * 255).astype(np.uint8)).save(output_path)

    print(f"Encoded {tiles_x}×{tiles_y} = {tiles_x * tiles_y} tiles")
    print(f"Output: {w}×{h} @ effective {tile_size/model_size * 100:.0f}% scale")
```

---

*Document created: 2026-02-01*
*For: Large format print support in StegaStamp*
