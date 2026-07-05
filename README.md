# kolam-models

Model files downloaded by the Kolam photo app's one-time in-app setup.
Kolam verifies every download against SHA-256 checksums pinned in the app;
these files never change within a release tag.

## Contents (release `models-v1`)

| file | what | source weights | license |
|---|---|---|---|
| vision_model.onnx | CLIP ViT-B/32 image encoder (fp32, opset 17) | [laion/CLIP-ViT-B-32-DataComp.XL-s13B-b90K](https://huggingface.co/laion/CLIP-ViT-B-32-DataComp.XL-s13B-b90K) | MIT |
| text_model.onnx | CLIP text encoder (same weights) | same | MIT |
| tokenizer.json | CLIP BPE tokenizer | same lineage | MIT |

ONNX exports produced with open_clip + torch.onnx (weights unmodified,
folded to initializers, verified bit-identical outputs vs the PyTorch
originals). Attribution: weights by [LAION](https://laion.ai/), trained on
DataComp-1B ([mlfoundations/open_clip](https://github.com/mlfoundations/open_clip)).
Redistributed under the MIT license of the original weights.
