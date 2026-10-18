---
title: "How to Train YOLO Models"
last_modified_at: 2026-10-18
github_link: "https://gist.github.com/kymadogg/c967941d8c568afc8fab2b427e222031"
github_repo: "kymadogg/yolo_snippets"
cover_img: "../assets/images/yolo/val_batch0_labels.jpg"
classes: wide
excerpt: "How to use Robolytics, YOLO and other tools to build your own computer vision model."
categories:
  - Tech Guide
tags:
  - computer vision
  - python
rating: 2
rating_max: 5
rating_icon: "/assets/images/wm_can.png"
---

<div class="post-meta-bar">
  {% include github-repo.html %}
  {% include rating.html rating=2 %}
</div>

> this guide is somewhat incomplete and is currently being revised

I first learned how to make my own YOLO model in order to create the sensor observation input for my visual localization project. This guide is split into two distinct parts: the first is gathering and labeling data and the second is how to train the model. For training the model, I'll cover how to make things work both locally (AMD dGPU) and using google colab.

{% include youtubePlayer.html id='oFgz4IUntSk' %}

## Gathering & Labeling Images
First step is figuring out what you want to detect in the first place. My example has to do with detecting objects for a specific robotics competition game. The objects I chose to label are shown below:

> put image here of all objects that will be labeled

### Labeling with Roboflow
Im not going into too much detail since this is pretty simple to do, I recommend using Roboflow and reading their tutorials. They also have a python library which makes it super easy to download the annotated images to either a colab notebook or a local directory.

Note that you do have to generate an API key in order to use the python package. Just go to roboflow settings and the option to generate one should be right there.

<div align="center">
  <img src="../assets/images/yolo/labeled_rf.png" alt="labeling with roboflow" />
</div> 
<p style="text-align: center;"><strong>Figure 1:</strong> Labeled objects in the Roboflow UI</p>

My model on [Roboflow](https://app.roboflow.com/kylie-herbstzuber/vex_override/4).

### Dealing with False Positives
Sometimes, your dataset is not diverse enough and false positives occur. For example, I forgot that there is more than one blue object that can be found on the field. The result of that mistake was that blue pins were being mistaken for blue goals. 

<div style="display: flex; justify-content: center; gap: 8px;">
  <img src="../assets/images/yolo/false_blue_goal.png" alt="false detections" style="width: 50%;" />
  <img src="../assets/images/yolo/false_2.jpg" alt="false detections 2" style="width: 50%;" />
</div>
<p style="text-align: center;"><strong>Figure 2:</strong> Examples of false positive detections</p>

This mistake was fixed by adding a images with blue goals next to blue pins and just blue pins (no goals/ labeled objects visible) to let the model know that blue pins are different and should not be labeled. Thankfully it only took about 30-40 images pre-augmentation to eliminate those false positives.

<div align="center">
  <img src="../assets/images/yolo/blue_pins_only.jpg" alt="only blue pins, no labeled objects" />
</div> 
<p style="text-align: center;"><strong>Figure 3:</strong> An unlabeled image to show the model that pins are not goals</p>

### Augmenting Data
Sometimes using basic images is not enough. For example, if your camera is moving at high speeds you may want to simulate motion blur in your training data. 

<div style="display: flex; justify-content: center; gap: 8px;">
  <img src="../assets/images/yolo/not_augmented.jpg" alt="not augmented image" style="width: 50%;" />
  <img src="../assets/images/yolo/augmented.jpg" alt="augmented image" style="width: 50%;" />
</div>
<p style="text-align: center;"><strong>Figure 4:</strong> Non-augmented image (left) vs  image augmented with motion blur (right)</p>

Roboflow lets you easily apply this by clicking a few checkboxes in the version settings when you are tagging a "version" or release of your dataset. 

## Training the Model
While the setup may look different for local vs colab, the actual python script to train the model (generate weights) is basically identical.

First, import each library that will be used
```py
from roboflow import Roboflow
from ultralytics import YOLO
from pathlib import Path
```

The next part of the code deals with setting up downloading the dataset from roboflow:
```py
rf = Roboflow(api_key="api-key")
project = rf.workspace("workspace").project("project_name")
version = project.version(4) 
dataset = version.download("yolov11") 
```
Make sure all of the information is correct, since you will get an error if the API can't find the version of your dataset that you are specifying.

The next part has to do with loading the base weights and making sure the path to them is known.
```py
model = YOLO('yolo11n.pt') 
weights_path = Path('yolo11n.pt')
if not weights_path.exists():
  raise FileNotFoundError(f"Base weights not found: {weights_path}")

model = YOLO(str(weights_path)) 
```
Finally you train the model by letting the model know where all of the data is by pointing to the main configuration file (`data.yaml`). 
```py
results = model.train(
  data=f"{dataset.location}/data.yaml",
  epochs=100,
  imgsz=640,
  plots=True
)

model.export(format='onnx')
```

### Locally (AMD)
Getting things setup locally was a bit of a pain, mostly because of pytorch. AMD requires a specific version of torch, which depends on the version of ROCm installed which ultamately depends on which GPU you have. I have a framework 16 with the AMD Radeon 7700S, so I use ROCm 6.4. According to AMD's docs and the framework forum, the correct version of PyTorch is `2.9.1+rocm6.4`. Other dependencies include `ultralytics` and `roboflow`. 

#### Confirmation
Running this code snippet will show what devices are available and which version of PyTorch is installed.

```py
import torch

# make sure i set things up correctly 
print(f"PyTorch version: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"GPU count: {torch.cuda.device_count()}")

if torch.cuda.is_available():
  print(f"GPU name: {torch.cuda.get_device_name(0)}")
  print(f"GPU memory: {torch.cuda.get_device_properties(0).total_memory / 1e9:.1f} GB")
```
Make sure your dGPU is detected before trying to train. your CPU/iGPU will not be happy if it defaults to that.

### Google Colab
If you either do not want to go through the setup process or do not have a dGPU, cloud computing is always an option. Google Colab is a pretty accessable way to run heavy workloads and all you need is a gmail/google drive account. Below is what my Google Colab notebook looks like for training a model.

<div align="center">
  <img src="../assets/images/yolo/colab.png" alt="Google Colab Notebook example" />
</div>

## Links & References
- [ROCm 6.4 Release Notes](https://rocm.docs.amd.com/en/docs-6.4.0/about/release-notes.html#rocm-6-4-0-release-notes)
- [Ultralytics](https://www.ultralytics.com/yolo)
- [Roboflow](https://roboflow.com/)



