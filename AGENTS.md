

Use uv, not pip

Write clean code

portfolio/main_portfolio is my portfolio github

Use the current dir for the current project github

Current project: We will be making a google quick draw clone for my personal portfolio

We will use the freely available google quickdraw dataset:
github.com/googlecreativelab/quickdraw-dataset

For simplicity, we will only use 10 labels from the dataset

We will give the user the option to use three nets (both of which we will train/finetune)
1. CNN from scratch
2. Finetuned head of MobileNetV2
- https://pytorch.org/hub/pytorch_vision_mobilenet_v2/

3. Finetuned head of EfficientNet
- https://docs.pytorch.org/vision/main/models/efficientnet.html

I want a live distribution of current label confidence, as well as throughput and latency statistics for the current model

We will be computing on the edge using ONNX

Use my NVIDIA graphics card for training

Train in the current project directory, then export to ONNX.

