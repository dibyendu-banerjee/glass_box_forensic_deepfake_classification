<div align="center">
  <img src="https://capsule-render.vercel.app/render?type=soft&color=auto&height=200&section=header&text=Deepfake%20Detection%20AI&fontSize=50" width="100%" />

  <br/>

  <p>
    <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
    <img src="https://img.shields.io/badge/Gemini-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
    <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
    <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  </p>

  <h3>🔍 High‑Precision AI Image Authenticity Verification</h3>
  <p><i>Distinguishing between human photography and AI‑generated synthesis using Vision Transformers and forensic analysis.</i></p>
</div>

---

# 📜 Executive Summary
This project presents a comprehensive pipeline for distinguishing **AI‑generated images** from **real photographs**. It integrates dataset sampling, model inference, statistical metrics, confidence calibration, misclassification visualization, and external validation with Gemini. The workflow is designed to be reproducible, interpretable, and professionally aligned with digital forensics and content authenticity verification.

---

# 🔬 Methodological Rationale
- **Dataset**: Balanced benchmark from Hugging Face ensures diversity of samples.  
- **Binary Mapping**: Simplifies evaluation into “real” vs “fake” categories.  
- **Confidence Analysis**: Evaluates whether certainty correlates with correctness.  
- **Error Inspection**: Prioritizes high‑confidence misclassifications for diagnosis.  
- **External Validation**: Gemini provides forensic reasoning to complement metrics.  

---

# 📊 Evaluation Framework
1. Core metrics: Accuracy & precision  
2. Extended metrics: Recall & F1 score  
3. Confusion matrix visualization  
4. Confidence distribution histograms  
5. Error analysis with visual inspection  

---

# 📚 Section‑by‑Section Explanations

### Section 1 – Imports, Dataset Load, and Sampling
Essential libraries are imported, the dataset is loaded, and a reproducible sample of 1000 images is drawn.
<img width="1879" height="781" alt="image" src="https://github.com/user-attachments/assets/50fe29fa-bf92-4e0c-a8c5-c418ba8b8be8" />


### Section 2 – Inference Loop and Core Metrics
Images are preprocessed, passed through the model, predictions mapped to binary labels, results saved to CSV, and accuracy/precision computed.

### Section 3 – Extended Metrics and Confusion Matrix
Recall, F1 score, and a confusion matrix are computed and visualized to highlight strengths and weaknesses.

### Section 4 – Confidence Distribution Analysis
Histograms compare confidence scores for correct vs incorrect predictions, revealing calibration quality.

### Section 5 – High‑Confidence Errors
The top 10 most confident misclassifications are extracted and displayed for diagnostic review.

### Section 6 – Visualizing Real→Fake Misclassifications
Real images misclassified as fake are displayed with confidence annotations.
<img width="1014" height="462" alt="image" src="https://github.com/user-attachments/assets/2babbd82-ccf5-46a5-9689-a4f005d1f17e" />


### Section 7 – Visualizing Fake→Real Misclassifications
AI‑generated images misclassified as real are displayed similarly.
<img width="1015" height="462" alt="image" src="https://github.com/user-attachments/assets/d9df2c4c-10d3-4f8d-b7ae-7a19cdfea107" />


### Section 8 – Gemini Analysis on Fake→Real Errors
Gemini is prompted to classify and explain misclassified fake images predicted as real.

### Section 9 – Gemini Analysis on Both Error Types
Gemini evaluates both misclassification directions, providing balanced forensic reasoning.

### Section 10 – Forensic‑Style Gemini Prompting
A richer forensic prompt elicits detailed explanations of texture, lighting, anatomy, and plausibility.

---

# ✅ Conclusion
This pipeline demonstrates a holistic approach to deepfake detection: combining machine learning inference, statistical rigor, visual diagnostics, and generative AI reasoning. It is technically sound, reproducible, and aligned with professional best practices in AI evaluation and interpretability.

---
![Uploading image.png…]()


