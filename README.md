
# 🧠 CLIP-Based Advertisement Detection

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python" />
  <img src="https://img.shields.io/badge/Model-OpenAI%20CLIP-green" />
  <img src="https://img.shields.io/badge/Framework-PyTorch-red?logo=pytorch" />
  <img src="https://img.shields.io/badge/Platform-Jupyter-orange?logo=jupyter" />
</p>

## 📌 Project Overview

This project uses **CLIP (Contrastive Language–Image Pre-training)**, a vision-language model developed by OpenAI, to identify whether an image contains an advertisement or non-advertisement content.

The system uses zero-shot image classification by comparing an input image with predefined natural-language descriptions.

It calculates similarity scores and generates confidence estimates for advertisement and non-advertisement categories.

## 🎯 Objectives

- 🔍 Identify advertisement and non-advertisement images.
- 🧠 Utilize a pretrained CLIP vision-language model.
- 🖼️ Compare images with text-based descriptions.
- 📊 Calculate classification scores using Softmax.
- 📈 Visualize category-wise confidence scores.
- ⚡ Support GPU acceleration using CUDA when available.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| PyTorch | Deep learning framework |
| OpenAI CLIP | Vision-language model |
| Hugging Face Transformers | Model loading and preprocessing |
| Pillow (PIL) | Image processing |
| NumPy | Numerical operations |
| Matplotlib | Result visualization |
| Scikit-learn | Additional analysis utilities |

## 📂 Project Structure

```text
CLIP-Advertisement-Detection/
│
├── 📓 CLIP_Test.ipynb
│
├── 📁 test/
│   ├── 📁 ad/
│   │   └── ad_00136.jpg
│   │
│   └── 📁 non_ad/
│       └── sample_image.jpg
│
└── 📄 README.md
```

## ⚙️ Installation

Install the required dependencies:

```bash
pip install transformers torch torchvision pillow requests matplotlib scikit-learn
```

## 🚀 Implementation Workflow

### 1️⃣ Import Required Libraries

Import the necessary Python libraries for model loading, image processing, computation, and visualization.

### 2️⃣ Load the Pretrained CLIP Model

Load the pretrained model:

```python
model_id = "openai/clip-vit-base-patch32"
```

The notebook uses:
- `AutoProcessor` for image and text preprocessing.
- `CLIPModel` for image-text similarity computation.

### 3️⃣ Configure Computing Device

Automatically detect the available computing device.

```python
device = 'cuda' if torch.cuda.is_available() else 'cpu'
```

- 🖥️ CUDA: GPU execution.
- 💻 CPU: CPU execution when CUDA is unavailable.

### 4️⃣ Define Advertisement Categories

The system defines two groups of text descriptions:

**Advertisement:**
- Professional advertisements with text and products.
- Commercial sports posters.
- Luxury brand advertisements.

**Non-Advertisement:**
- Natural photographs of people or babies.
- Casual room snapshots.
- Nature photography.
- Simple unedited pictures.

### 5️⃣ Image Classification

The `clip_classify()` function performs the following operations:

1. Load the input image.
2. Prepare image and text inputs.
3. Generate image-text similarity scores.
4. Apply Softmax to obtain relative scores.
5. Aggregate scores into advertisement and non-advertisement categories.
6. Display the classification results.

### 6️⃣ Visualization

Matplotlib generates a visualization containing:

- 🖼️ Original input image.
- 🟢 Advertisement confidence.
- 🟠 Non-advertisement confidence.
- 📊 Individual text-description scores.

## ▶️ How to Run

1. Open `CLIP_Test.ipynb` in Jupyter Notebook or Google Colab.
2. Install the required libraries.
3. Execute the notebook cells sequentially.
4. Update the input image path:

```python
local_image = "path/to/your/image.jpg"
```

5. Run the classification function:

```python
ad_p, non_ad_p = clip_classify(local_image)
```

6. View the final classification scores and visualization.

## 📊 Expected Output

The system generates:

- Original input image.
- Advertisement confidence score.
- Non-advertisement confidence score.
- Individual text-description similarity scores.

Example output format:

```text
Final Verdict:

Advertisement Confidence: XX.XX%
Non-Ad/Natural Confidence: XX.XX%
```

*Note: These are illustrative output fields, not measured results. Softmax scores are relative to the candidate descriptions and should not be interpreted as calibrated real-world probabilities.*

## 🧠 Model Information

| Parameter | Details |
|---|---|
| Model | CLIP |
| Architecture | ViT-B/32 |
| Pretrained Model | openai/clip-vit-base-patch32 |
| Approach | Zero-Shot Classification |
| Classification | Advertisement vs Non-Advertisement |
| Training | No additional training in this notebook |

## ⚠️ Limitations

- Classification depends on the quality of text descriptions.
- Softmax scores depend on the candidate labels provided.
- Ambiguous images may produce uncertain results.
- The model may misclassify visually similar advertisements and ordinary images.
- The current implementation uses predefined descriptions rather than a trained advertisement dataset.

## 🔮 Future Improvements

- Add more advertisement categories.
- Experiment with different CLIP architectures.
- Improve text prompts for better classification.
- Evaluate performance using a labelled test dataset.
- Develop a web-based interface for image classification.
- Explore retrieval-augmented classification and LLM-based explanations.

## 👨‍💻 Author

**Abhishek Gupta**

Computer Science & Engineering | Machine Learning | Computer Vision

---

⭐ If you find this project useful, consider giving it a star!

