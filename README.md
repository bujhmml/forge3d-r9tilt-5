# Image to Three.js miner

Generates a Three.js module for a prompt image through the competition witness: drafts, selection, rewrites against
renders and a final pick, within the per-prompt budget. Every module is centered on the origin and scaled uniformly to
fit the unit cube.

The last step can tilt the finished model. When the photo shows the object from above and the model is low (no taller than
0.7 of its width), the model is tilted about the X axis toward the height the photo was taken from, at most 22 degrees.
The height comes from the outline of the photo and one render of the untilted model. Tilting changes only the pose in the
unit cube: the shape, parts and materials stay the same, and the model is centered and scaled uniformly afterwards. The
judge looks at the model from fixed cameras, and the tilt brings those views closer to the photo. The numbers of this rule
(share of the height, limits, how low a model must be) were chosen by verdicts of a local copy of the round judge on
pictures of past rounds.

Entry point: `main.py` -> `async generate(image, seed, witness) -> str | None`. The plan is `ACTIVE_PLAN` in
`miner404/versions.py`.

## Live run

```sh
uv venv --python 3.13 .venv-live
uv pip install --python .venv-live/bin/python -r requirements.txt
git clone --branch miner-runtime-v0.1.5 --depth 1 https://github.com/404-Repo/404-gen-subnet.git ../404-sdk
```

Create `witness.json` next to `main.py`, with `witness_url` set to `https://witness.subnet404.xyz` and
`proof_parameters` set to the absolute path of `404-sdk/witness-server/verifier/params`. Then:

```sh
.venv-live/bin/python main.py --prompts prompts.txt --seed PUBLISHED_SEED --wallet-name NAME --wallet-hotkey HOTKEY
```

## Credits

The pipeline is a fork of [TiltGilt/VertexLoom](https://github.com/TiltGilt/VertexLoom) at 2385ec1, itself built on
taohunter251/lark-ridge, SmoothTight/newvictor, Rabbit692/sedge-hollow and research-somthing-t/lumen-kit.

A budget reserve setting is adapted from the public round-5 submissions taohunter251/knot-stack and
bottleneck-earbud/plover-gate.

The step plan, the stronger step gate, the detail and dark-color lines, the stretch fix and `miner404/powfix.py` follow
the public round-7 submission Olauge-Secret/whimbrel-carr-dub at a64d02a, itself a fork of this pipeline.

The pose line that keeps a long thin object on the diagonal shown in the photo follows the public round-7 submission
bottleneck-earbud/treecreeper-crag-hope at c186dae.

Retrying preview renders on gateway timeouts (HTTP 502 and 504) and rendering a slow multi-view preview one view at
a time follow the public round-7 and round-8 submissions of every523Thing (for example lantern27 and rowan64).

Tilting the finished model to match the photo follows the public submission TiltGilt/MeshHarbor; the camera fit is
written for this repository.

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
