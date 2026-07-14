# Schrödinger Bridge Morphing — Escher *Sky and Water* Demo

Morph one image into another with **entropy-regularized optimal transport**
(the *Schrödinger bridge*), solved by convolutional Sinkhorn — every iteration
is just two Gaussian blurs, so no dense cost matrix is ever built.

![preview](output/preview.gif)

The source images are a recreation of M.C. Escher's *Sky and Water I*
tessellation, built from scanned bird/fish cutouts:

- the **black** of the combined bird/fish grid flows into the black birds of a bird-only grid;
- the **white** of the combined grid flows into the white fish of a fish-only grid;
- the two morphs are gain-ramped to meet at a shared brightness and concatenated
  into a seamless loop.

## Run it

```bash
pip install -r requirements.txt   # plus ffmpeg on your PATH
jupyter lab schrodinger-bridge-demo.ipynb
```

Runs on CPU in a few minutes at the default `R=1024` working resolution.
Outputs land in `output/`: the individual frames, `bridge-loop-combined.mkv`,
and `preview.gif`.

## How it works

For the squared-distance cost, the Gibbs kernel of entropic OT is the **heat
kernel**, i.e. a Gaussian blur `G_σ` (Solomon et al., *Convolutional
Wasserstein Distances*, SIGGRAPH 2015). Sinkhorn iterates

```
u ← μ / G_σ(v),   v ← ν / G_σ(u)
```

until `u ⊙ G_σ(v) = μ` and `v ⊙ G_σ(u) = ν`. The bridge marginal at time
`t ∈ [0, 1]` is then

```
ρ_t = G_{σ√t}(u) ⊙ G_{σ√(1−t)}(v)
```

which equals `μ` at `t = 0` and `ν` at `t = 1` exactly (heat-semigroup
property). Rendering `ρ_t` over a grid of `t` values gives the morph frames.

Mid-bridge, mass concentrates into thin bright *caustic* ridges; the notebook
fixes the display scale from the endpoint frames and gamma-compresses with
`sqrt` so those ridges don't crush the rest of the image to black.

## Files

| path | what |
|---|---|
| `schrodinger-bridge-demo.ipynb` | the walkthrough |
| `data/*.png` | 1024² grayscale source images (tone-matched grids + targets) |
| `output/` | frames, MKV loop video, GIF preview (generated) |
