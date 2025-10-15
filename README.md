```markdown
# 🧠 Smart Product Pricing Challenge — ML Challenge 2025 🚀

> **“Price it right, sell it smart!”** 💡💸

---

## 📘 Project Description

In this project, a machine learning solution was developed to **predict optimal product prices** for e-commerce items using both **textual** and **visual** data.  
The dataset contained product **titles**, **descriptions**, **Item Pack Quantities (IPQ)**, and **images**.  
The objective was to build a model that understands these attributes holistically and determines the most suitable price for each product. 🛍️🤖📷

---

## 🧩 Problem Overview

**Goal:** Predict the `price` for each product based on its available features.

**Input Columns:**
- `sample_id` 🆔 – Unique identifier  
- `catalog_content` 📝 – Combined text field (title, description, IPQ)  
- `image_link` 🔗🖼️ – Product image URL  
- `price` 💲 – Target variable (only in training data)

---

## 📂 Dataset Details

- **Training Set:** `dataset/train.csv` — 75,000 samples 📈  
- **Test Set:** `dataset/test.csv` — 75,000 samples 🧪  
- **Sample Files:**  
  - `dataset/sample_test.csv`  
  - `dataset/sample_test_out.csv` ✅

---

## 🧠 Approach

1. **Data Preprocessing** 🧹  
   - Cleaned and normalized text data  
   - Parsed IPQ and extracted useful numerical information  
   - Handled missing values and removed outliers  

2. **Feature Engineering** 🔍  
   - Generated text embeddings using models such as **BERT** and **Sentence Transformers** ✍️  
   - Extracted image embeddings using **ResNet**, **EfficientNet**, and **CLIP** 🖼️  
   - Combined structured features like IPQ and text length statistics 📊  

3. **Modeling** 🔧  
   - Trained regression models including **LightGBM**, **CatBoost**, and **XGBoost** ⚙️  
   - Built multi-modal deep learning models combining text and image embeddings 🧩  
   - Performed hyperparameter tuning and model selection based on validation SMAPE  

4. **Ensembling** 🤝  
   - Combined multiple model predictions using weighted averaging and stacking for improved robustness ⚖️  

---

## 🧾 Evaluation Metric

**Symmetric Mean Absolute Percentage Error (SMAPE)** 📐

\[
\text{SMAPE} = \frac{1}{n} \sum \frac{| \text{pred} - \text{actual} |}{(|\text{actual}| + |\text{pred}|)/2}
\]

- Range: **0% – 200%** 🔁  
- Lower value indicates better performance ✅

---

## ⚠️ Rules & Constraints

- 🚫 **No external price lookup or scraping** (websites, APIs, or manual lookup).  
- ⚙️ Model size limited to **≤ 8 Billion parameters**  
- 📜 Only **MIT** or **Apache 2.0** licensed models allowed  
- 🔢 All predicted prices must be **positive float values**

---

## 📤 Submission Requirements

Required submissions:
- `test_out.csv` → Final predictions in the same format as `sample_test_out.csv` 🗂️  
- **1-page documentation** → Describing methodology, model architecture, and feature engineering 📝  
- Documentation template: `Documentation_template.md` 📎

---

## 💡 Key Highlights

- Combined **textual** and **visual** features for multi-modal learning 🧠+🖼️  
- Applied **transfer learning** for both text and images 🔁  
- Addressed **price outliers** and ensured stable predictions ⚖️  
- Utilized **ensemble modeling** to improve overall accuracy 🛡️  

---

## 📁 Project Structure

```

Smart_Product_Pricing_Challenge/
│
├── dataset/
│   ├── train.csv
│   ├── test.csv
│   ├── sample_test.csv
│   └── sample_test_out.csv
│
├── src/
│   ├── utils.py          # Helper functions for image download 🔗
│   └── test.ipynb        # Example notebook 📓
│
├── sample_code.py        # Example script 🧩
├── Documentation_template.md
└── README.md             # Project documentation 📘

```

---

## 🏁 Final Thoughts

This project demonstrates how **Machine Learning**, **Natural Language Processing**, and **Computer Vision** can be combined to solve real-world pricing challenges in e-commerce.  
The developed solution efficiently analyzes both **textual** and **visual** data to predict optimal prices with accuracy and interpretability.  

> 💬 *A truly smart model doesn’t just predict prices — it understands products.* 🧠💰🏆
```
