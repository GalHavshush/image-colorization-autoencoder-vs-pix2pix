# Image Colorization – Autoencoder vs Pix2Pix

This project explores deep learning based image colorization using two different approaches:

- A CNN Autoencoder  
- A Pix2Pix Conditional GAN  

The goal is to compare reconstruction quality, color realism, and generalization between standard encoder–decoder architectures and adversarial image-to-image translation.

This project was developed as part of the Advanced Topics in Deep Learning course.

---

## Contributors

- Amos Zohar  
- Gal Havshush  
- Ortal Nisim  
- Sagi Gotteiner  

---

## Dataset & Problem Formulation

We used the **20 UK Garden Birds Dataset** from Kaggle, which contains **1,500 RGB images** across **20 bird species** (75 images per species):  
https://www.kaggle.com/datasets/davemahony/20-uk-garden-birds

Each RGB image was converted to grayscale, resulting in:
- **1,500 grayscale images**
- **1,500 corresponding color images**
- **3,000 total images forming 1,500 grayscale–color training pairs**

These paired samples were used for both training and evaluation.

---

## Image Colorization as a Learning Problem

Image colorization is inherently ambiguous, as a single grayscale object may correspond to **multiple plausible color distributions depending on context**. This makes traditional **rule based colorization methods ineffective**.

Instead, deep learning models can learn **statistical color priors and semantic context** directly from data.

In this project, we compare two fundamentally different deep learning approaches:

- **CNN Autoencoder** based regression  
- **Conditional GAN (Pix2Pix)** based adversarial image to image translation  

---

## Project Objective

The main objectives of this project are:
- To evaluate which approach produces **more visually convincing colorizations**
- To analyze whether **adversarial training provides a significant advantage**
  over standard reconstruction based learning
- To compare **sharpness, realism, and color consistency** of bird image colorization

This comparison allows us to directly assess the tradeoff between **stability of autoencoders** and the **perceptual realism of GAN based models**.

---

## Models Implemented

### 1. CNN Autoencoder
- Encoder–decoder architecture  
- Learns pixel-wise color reconstruction  
- Trained using reconstruction loss  

### 2. Pix2Pix (Conditional GAN)
- U-Net generator  
- PatchGAN discriminator  
- Learns realistic color distributions using adversarial loss  
- Produces sharper and more visually appealing results  

---

## Training & Evaluation

- Dataset split into training and validation sets  
- Models trained using supervised learning  
- Evaluation performed visually and quantitatively  
- Side by side comparison between:
  - Grayscale input  
  - Autoencoder output  
  - Pix2Pix output  
  - Ground truth color image  

---

## Key Observations

- Autoencoder produces stable but blurry colorizations  
- Pix2Pix generates sharper outputs with more realistic textures  
- Adversarial training improves perceptual quality  
- GAN based models better capture fine spatial details  

---

## Notebooks (Google Colab)

- [Training Notebook](https://colab.research.google.com/drive/103UP9D2ooZozwd3sdvauKNeWhik7YQUH?usp=sharing)  
- [Test Notebook](https://colab.research.google.com/drive/1VRvfrBPq1YDtNhoI4fm9bWsTqF_lioTK?usp=sharing)  

---

