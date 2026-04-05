## 📊 Dataset Overview

The Skin Disorder dataset is a healthcare dataset designed to support the classification and early prediction of erythemato-squamous diseases using clinical and histopathological features. These diseases are often difficult to diagnose due to overlapping symptoms and similar microscopic characteristics, making this dataset valuable for machine learning applications in medical diagnosis.

The dataset consists of **34 attributes**, including **33 input features** and **1 target variable** representing different classes of skin diseases. The features are divided into two main categories:

### Clinical Features (12 attributes)
These are observed directly from the patient, such as erythema, scaling, itching, and family history.

### Histopathological Features (22 attributes)
These are derived from microscopic examination of skin samples, capturing detailed biological characteristics.

Most feature values range from **0 to 3**, where:
- **0** indicates absence  
- **3** indicates maximum presence  
- **1 and 2** represent intermediate levels  

Additionally:
- **Family history** is binary (0 or 1)  
- **Age** is a continuous numerical feature  

The dataset includes cases of six common skin diseases:
- Psoriasis  
- Seborrheic dermatitis  
- Lichen planus  
- Pityriasis rosea  
- Chronic dermatitis  
- Pityriasis rubra pilaris  

Due to the similarity in symptoms and disease progression patterns, this dataset is well-suited for:
- Classification problems  
- Predictive modeling  
- Healthcare decision support systems  

It enables the development of machine learning models that can assist doctors in early diagnosis and accurate differentiation of skin disorders, potentially reducing the need for invasive procedures like biopsies.
