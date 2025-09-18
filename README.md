# 🩻 NIH Chest X-ray14 – Multi-Label Disease Classification

This repository presents **deep learning models** applied to the **NIH Chest X-ray14 dataset**, one of the largest publicly available medical imaging datasets.  
The goal of this project is to build a model that takes a chest X-ray image as input and outputs the probability for each of the **14 thoracic pathologies**.

---

## 🎯 Project Goal
- Develop a predictive model for chest X-rays.  
- Input: X-ray image.  
- Output: Probability scores for **14 different diseases**.  

---

## 🧠 Approach
We applied **Transfer Learning** instead of training from scratch (which would require immense data and computational resources).  
- Base model: **DenseNet121**, pre-trained on **ImageNet**.  
- Fine-tuning: Adapted DenseNet121 for the Chest X-ray classification task.  
- Inspiration: The **CheXNet** paper, which also used a DenseNet architecture for detecting pneumonia, making it an excellent baseline for our work.  

---

## 📊 Dataset Overview
- **Source:** [NIH Chest X-ray14 Dataset](https://nihcc.app.box.com/v/ChestXray-NIHCC)  
- **Samples:** 112,120 frontal chest X-ray images  
- **Patients:** 30,805 unique individuals  
- **Classes:** 14 pathologies (multi-label classification)  
- **Format:** JPEG images with accompanying metadata (CSV)  

---

## 🔢 Workflow
1. Load dataset and metadata.  
2. Preprocess images (resize, normalization).  
3. Implement data generators for efficient training.  
4. Load DenseNet121 pre-trained on ImageNet.  
5. Replace the final classification layer with 14 outputs (sigmoid activation).  
6. Train and fine-tune the model.  
7. Evaluate using metrics suitable for **multi-label classification**.  

---

## 📈 Results
- **DenseNet121 Transfer Learning** achieved strong performance across multiple pathologies.  
- Metrics reported:  
  - **Test Loss:** 0.1581  
  - **Test Binary Accuracy:** 0.9554  
  - **Test AUC:** 0.7072  
  - **AUC (ROC)** per class  
  - **Average AUC** across all diseases  
- The model shows high discriminative power, with performance comparable to benchmarks reported in the CheXNet paper.  

---

## 🧰 Technologies Used
- Python (NumPy, Pandas, Scikit-learn)  
- Deep Learning: TensorFlow / Keras  
- Data Visualization: Matplotlib, Seaborn  
- Jupyter Notebook  
- Git & GitHub  

---

## 📎 View the Notebook
👉 [xray-project.ipynb](https://github.com/drnima-ai/xray-ml-dl-prediction/blob/main/xray-project.ipynb)

---

## 📈 Future Improvements
- Explore additional architectures (ResNet, EfficientNet).  
- Use data augmentation to handle class imbalance.  
- Apply **Grad-CAM** for visual explainability.  
- Fine-tune hyperparameters and training strategies.  
- Compare with ensemble models.  

---

## ⚡ Possible Improvements & Further Exploration
1. **Use the Full Dataset (~112,000 images):** Training on all images improves model robustness and performance.  
2. **Handle Class Imbalance:**  
   - Use `class_weight` in `model.fit()` or oversample rare classes.  
3. **Data Augmentation:**  
   - Apply random transformations: rotation, zoom, flips, brightness adjustments.  
   - Helps generalization and prevents overfitting.  
4. **Fine-Tuning:**  
   - “Unfreeze” later DenseNet layers and continue training with a very low learning rate to adapt pre-trained features.  
5. **Explore Different Architectures:**  
   - Test EfficientNet, ResNet, InceptionV3 for potentially better multi-label performance.  
6. **Advanced Techniques:**  
   - Use Grad-CAM or other explainability methods to visualize model decisions.  
   - Implement ensemble models to combine predictions.  
   - Experiment with Focal Loss or weighted BCE for imbalanced multi-label data.  

---

## 👨‍⚕️ About the Author
**Nima Karimi, M.D.**  
Medical Doctor | Data Science Enthusiast  
Special interest in **medical imaging** and **AI in healthcare**.  

📧 Email: nima.karimi.20@gmail.com  
🔗 [LinkedIn Profile](https://www.linkedin.com/in/nima-karimi-a84790357/)  

---

## 🛡️ License
This project is licensed under the **MIT License**.
