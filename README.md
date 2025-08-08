# Early-disease-detection-in-X-rays-with-localization
This notebook will provide you the whole source code with dataset of 25000 xray images with their masks available on demand
🩻 Early Disease Detection in X-rays with Localization
This project presents a deep learning solution for early detection and localization of diseases from chest X-ray images. It is designed to assist in medical diagnosis by simultaneously identifying disease presence and highlighting affected regions through pixel-wise segmentation.

🔍 Project Overview
The approach leverages a multi-task learning framework that combines both classification and segmentation into a single model. The model is trained on chest X-rays along with corresponding segmentation masks that indicate disease regions.

Classification Task: Determines the disease category present in the X-ray.

Segmentation Task: Localizes diseased regions using pixel-level annotations (masks), enabling visual interpretability.

By addressing both tasks jointly, the model improves diagnostic performance and encourages feature sharing across tasks.

🧠 Model Architecture
A custom multi-task U-Net architecture (build_multi_task_unet()) was implemented to handle both classification and segmentation in parallel. The model branches out after the encoder to produce:

A segmentation map for localizing abnormalities.

A classification output for predicting the disease category.

🧪 Training & Evaluation
The model is optimized using categorical crossentropy loss for both tasks.

Evaluation metrics include:

Mean Intersection over Union (IoU) for segmentation

Accuracy for classification

This balanced setup ensures that the model not only learns to recognize diseases but also understands where they manifest in the X-ray images.

🎯 Objectives Achieved
Accurate classification of multiple disease categories.

Visual localization of abnormalities aligned with clinical relevance.

Unified model architecture capable of handling both tasks efficiently.

🚀 Future Enhancements
Extend to more complex diseases and imaging modalities.

Improve segmentation accuracy using advanced loss functions or attention mechanisms.

Integrate into a clinical decision-support system with an interactive UI.

