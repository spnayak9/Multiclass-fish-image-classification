# Multiclass Fish Image Classification

## Project Description

This project focuses on multiclass image classification of fish species using deep learning models. The key steps involved are:

1.  **Data Loading and Exploration:** The fish image dataset was loaded from a zip file and extracted. Initial data visualization, including bar plots and a pie chart, was performed to understand the distribution of different fish species in the training and testing datasets. Sample images with their sizes were also displayed.
2.  **Image Preprocessing and Data Loading:** A transformation pipeline was defined for image preprocessing, including resizing, random horizontal flips, random rotations, random affine transformations, conversion to tensor, and normalization. DataLoaders were created for the training, validation, and testing datasets to handle batch processing and data augmentation.
3.  **Simple CNN Model:** A custom convolutional neural network (CNN) model was defined and trained from scratch on the dataset. The model's architecture, training process (loss and accuracy per epoch), and evaluation metrics (accuracy, precision, recall, and F1 score) were presented and visualized with a confusion matrix. The trained CNN model was saved.
4.  **Pretrained Model Evaluation:** Several pretrained models (VGG16, ResNet50, MobileNet, InceptionV3, EfficientNetB0) were loaded and fine-tuned on the fish dataset by replacing their classification layers. Each pretrained model was evaluated using accuracy, precision, recall, and F1 score, and their performance was visualized with confusion matrices. The state dictionaries of the fine-tuned pretrained models were saved.
5.  **Model Comparison:** The performance metrics of all trained models (simple CNN and pretrained models) were compared in a table and visualized with a bar chart to identify the best-performing model.
6.  **Streamlit Application:** A Streamlit web application was created to allow users to upload a fish image and get a prediction using either the simple CNN model or the best-performing pretrained model (EfficientNetB0, based on the comparison). The application loads the saved model weights and performs the prediction.

## Problem Statement

Accurate identification of fish species is crucial for various applications, including fisheries management, ecological monitoring, and biodiversity studies. Traditional methods of fish identification can be time-consuming and require specialized expertise. This project aims to develop an automated system for multiclass fish image classification using deep learning techniques. The goal is to build and evaluate several convolutional neural network models, including a custom CNN and several fine-tuned pretrained models, to accurately classify fish species from images. The project also includes the development of a user-friendly web application to demonstrate the classification capability.

## Project Approach

The approach taken in this project to address the multiclass fish image classification problem involves the following key steps:

1.  **Data Acquisition and Preparation:** The fish image dataset is obtained from a zip file and extracted. Initial exploratory data analysis (EDA) is performed through visualizations like bar plots and a pie chart to understand the class distribution and identify potential data imbalances. Sample images are displayed to visualize the data.
2.  **Image Preprocessing and Augmentation:** A robust image transformation pipeline is designed and implemented. This pipeline includes resizing images to a consistent dimension, applying data augmentation techniques such as random horizontal flips, rotations, and affine transformations to increase the dataset size and improve model generalization. The images are then converted to PyTorch tensors and normalized using standard ImageNet statistics.
3.  **DataLoader Creation:** DataLoaders are created for the training, validation, and testing datasets. These DataLoaders handle batching, shuffling (for the training set), and loading the preprocessed images and their corresponding labels efficiently, leveraging multiple workers and pinned memory for improved performance.
4.  **Model Development and Training:**
    *   **Simple CNN:** A custom convolutional neural network architecture is defined from scratch. This model is trained using the preprocessed training data, with the training process monitored for loss and accuracy over multiple epochs.
    *   **Transfer Learning with Pretrained Models:** Several popular pretrained CNN models (VGG16, ResNet50, MobileNet, InceptionV3, and EfficientNetB0) are loaded. The convolutional bases of these models are frozen, and their final classification layers are replaced with new layers designed to output the 11 fish classes. These modified models are then fine-tuned on the fish dataset, allowing the models to leverage the learned features from a large dataset while adapting to the specific fish classification task.
5.  **Model Evaluation:** After training, each model (the simple CNN and the fine-tuned pretrained models) is evaluated on the test dataset using standard classification metrics: accuracy, precision, recall, and F1 score. Confusion matrices are generated to provide a detailed view of the models' performance across each fish class.
6.  **Model Comparison and Selection:** The evaluation metrics of all trained models are compiled and presented in a table and a bar chart for a clear comparison. This analysis helps identify the best-performing model based on the chosen metrics.
7.  **Streamlit Application Development:** A user-friendly web application is developed using Streamlit. This application allows users to upload their own fish images and utilize either the simple CNN model or the best-performing pretrained model (identified in the comparison step) to predict the fish species. The application loads the saved model weights and applies the necessary preprocessing before making a prediction.

## Model Evaluation Results

The performance of the simple CNN model and the fine-tuned pretrained models was evaluated on the test dataset using Accuracy, Precision, Recall, and F1 Score. The table below summarizes the results:

| Model           | Accuracy (%) | Precision (%) | Recall (%) | F1 Score (%) |
|-----------------|--------------|---------------|------------|--------------|
| Simple CNN      | 93.22        | 93.69         | 93.22      | 93.07        |
| VGG16           | 97.96        | 98.09         | 97.96      | 97.95        |
| ResNet50        | 97.43        | 97.44         | 97.43      | 97.32        |
| MobileNet       | 97.80        | 97.82         | 97.80      | 97.64        |
| EfficientNetB0  | **98.24**    | **97.85**     | **98.24**  | **98.04**    |

Based on these metrics, the **EfficientNetB0** model achieved the highest accuracy, recall, and F1 score, making it the best-performing model among those evaluated for this multiclass fish image classification task.

## Summary and Conclusion

This project successfully demonstrates the application of deep learning techniques for multiclass fish image classification. We explored both a custom-built CNN model and several fine-tuned pretrained models (VGG16, ResNet50, MobileNet, InceptionV3, and EfficientNetB0).

The evaluation results clearly show that leveraging pretrained models through transfer learning significantly improves performance compared to training a simple CNN from scratch on this dataset. Among the pretrained models evaluated, **EfficientNetB0** achieved the highest accuracy (98.24%) and strong performance across other metrics (Precision, Recall, and F1 Score), indicating its suitability for this classification task.

The developed Streamlit application provides a practical way to utilize the trained models for classifying new fish images, showcasing the potential for deploying such models in real-world applications like fisheries monitoring or educational tools.

Future work could involve exploring additional data augmentation techniques, experimenting with other state-of-the-art pretrained models, implementing more advanced fine-tuning strategies, or investigating techniques to address potential class imbalances if they exist in the dataset.