# 🌊 Underwater Image Super-Resolution (UISR)

This project explores **Underwater Image Super-Resolution (UISR)** using **deep learning-based approaches** such as **SRGAN** and **ESRGAN**. The aim is to enhance the quality of degraded underwater images, addressing issues like **low visibility, color distortion, noise, and scattering**, thereby improving underwater exploration, research, and monitoring.

---

## 📌 Project Overview
Underwater environments present unique challenges in image acquisition. Poor lighting, turbidity, and scattering often lead to **low-resolution and noisy images**.  
This project applies **Generative Adversarial Networks (GANs)** to super-resolve underwater imagery for applications in:
- Marine biology  
- Environmental monitoring  
- Search & rescue operations  
- Surveillance and exploration  

We focus on **comparative evaluation of SRGAN and ESRGAN** to analyze their ability to improve resolution, reduce distortions, and enhance perceptual quality.

---

## 📚 Literature Review
- **SRGAN (Ledig et al., CVPR 2017)**: Introduced adversarial learning for photo-realistic super-resolution.  
- **ESRGAN (Xintao et al., ECCV Workshops 2018)**: Improved SRGAN with Residual-in-Residual Dense Blocks (RRDB), relativistic loss, and better perceptual loss functions.  
- **Islam et al. (ICRA 2020)**: Proposed residual multipliers for underwater image SR, showing strong performance in noisy environments.  
- Other works (Nah et al. 2017, Shi et al. 2016) provide contributions in dynamic scene deblurring and real-time SR networks.  

---

## 🔬 Datasets Used
- **USR-248**: Tailored dataset containing diverse underwater images affected by noise, low visibility, and distortions.  
- **UFO-120**: Dataset designed for both resolution enhancement and underwater degradation correction.  

---

## ⚙️ Algorithms
### 🔹 SRGAN
- **Generator + Discriminator adversarial framework**  
- Uses **perceptual loss (VGG-based)** to preserve content & texture  
- Produces sharper images compared to traditional interpolation  

### 🔹 ESRGAN
- Removes **Batch Normalization** for better pixel-level learning  
- Introduces **Residual-in-Residual Dense Blocks (RRDB)**  
- Uses **relativistic discriminator** to judge realism  
- Improves fine detail preservation & reduces artifacts  

---

## 📊 Evaluation Metrics
We evaluate models using:
- **RMSE** (Root Mean Squared Error) – pixel difference  
- **PSNR** (Peak Signal-to-Noise Ratio) – reconstruction quality  
- **SSIM** (Structural Similarity Index) – structural similarity (closer to 1 = better)  
- **NIQE** (Natural Image Quality Evaluator) – no-reference perceptual score  

---

## 🖼️ Results
- **SRGAN**: Improved sharpness but with some artifacts.  
- **ESRGAN**: Achieved higher perceptual quality, better texture preservation, and lower noise.  
- Quantitatively, ESRGAN outperformed SRGAN in **PSNR, SSIM, and NIQE**.  

---

## 🎥 Video Super-Resolution
We extended the approach to videos:  
1. Extract frames from low-res video.  
2. Apply SRGAN/ESRGAN on each frame.  
3. Reconstruct enhanced video from super-resolved frames.  
4. Apply temporal smoothing to reduce flickering.  

Applications: **surveillance enhancement, underwater exploration, streaming quality improvement**.  

---

## 🚀 Future Work
- Develop underwater-specific GAN architectures.  
- Combine **multi-modal sensor data** (LiDAR, acoustic, spectral imaging) with visual inputs.  
- Improve **temporal consistency** in video super-resolution.  
- Explore real-time UISR for field applications.  

---

## 📂 Repository Structure
.
├── data/ # USR-248, UFO-120 datasets (links or preprocess code)
├── models/ # SRGAN & ESRGAN implementations
├── notebooks/ # Training & evaluation notebooks
├── results/ # Generated images & metrics
├── video_sr/ # Frame extraction & reconstruction scripts
└── README.md


---

## 📚 References
- Ledig et al., *SRGAN: Photo-Realistic Single Image Super-Resolution Using a GAN*, CVPR 2017.  
- Xintao et al., *ESRGAN: Enhanced Super-Resolution GAN*, ECCV 2018 Workshops.  
- Islam et al., *Underwater Image Super-Resolution Using Deep Residual Multipliers*, ICRA 2020.  
- Shi et al., *Efficient Sub-pixel CNN for Real-time SR*, CVPR 2016.  
- Nah et al., *Deep Multi-scale CNN for Dynamic Scene Deblurring*, CVPR 2017.  

---

## 📝 License
MIT License  
