&#x20;***Problem Set 01: CNN-Based Pneumonia Classification***



&#x20;**1. Introduction**



This project uses a Convolutional Neural Network (CNN) to classify pediatric chest X-ray images into two categories:



\- NORMAL

\- PNEUMONIA



The main objective is to train a deep learning model that can recognize visual patterns in chest X-ray images and classify them into the appropriate category.



&#x20;**2. Dataset Description**



The dataset contains pediatric anterior-posterior chest X-ray images.



The dataset has three original folders:



\- Train

\- Test

\- Validation



The original training folder contains:

\- NORMAL: 1,341 images

\- PNEUMONIA: 3,875 images



The original validation folder contained only 16 images. Therefore, it was not used for validation. Instead, the original training dataset was divided into:



\- 80% training data: 4,172 images

\- 20% validation data: 1,044 images



The original test dataset was kept separate and contained 624 images:

\- NORMAL: 234 images

\- PNEUMONIA: 390 images



&#x20;**3. Data Preprocessing**



The following preprocessing steps were applied:



1\. Images were resized to 150 × 150 pixels.

2\. Images were converted into grayscale.

3\. Images were converted into PyTorch tensors.

4\. The training dataset was divided into training and validation sets using a fixed random seed of 42.

5\. A batch size of 32 was used.



Class weights were also applied in the loss function to help address the imbalance between NORMAL and PNEUMONIA images.



&#x20;**4. CNN Model Architecture**



A custom Convolutional Neural Network was developed using PyTorch.



The model contains:



\- Three convolutional layers.

\- ReLU activation functions.

\- Max pooling layers.

\- Adaptive average pooling.

\- A fully connected layer.

\- A dropout layer with a dropout rate of 0.5.

\- A final output layer with two classes.



The model uses Cross Entropy Loss with class weights and the Adam optimizer.



The learning rate was set to 0.001.



&#x20;**5. Training Methodology**



The CNN was trained for 5 epochs using the training dataset.



During training, the model learned image features through forward propagation and backpropagation.



Validation data was used to monitor the model's performance during training.



The final training and validation accuracy were:



\- Training accuracy: 92.07%

\- Validation accuracy: 94.73%



&#x20;**6. Testing and Evaluation**



After training, the model was evaluated using the separate test dataset.



The obtained test accuracy was:



&#x20; **= 78.37%**



&#x20;***Classification Report***



| Metric | NORMAL | PNEUMONIA |

|---|---:|---:|

| Precision | 0.8898 | 0.7565 |

| Recall | 0.4829 | 0.9641 |

| F1-score | 0.6260 | 0.8478 |

| Support | 234 | 390 |



&#x20;***Confusion Matrix***



| Actual / Predicted | NORMAL | PNEUMONIA |

|---|---:|---:|

| NORMAL | 113 | 121 |

| PNEUMONIA | 14 | 376 |



The model correctly classified 113 NORMAL images and 376 PNEUMONIA images.



&#x20;**7. Findings and Discussion**



The model achieved 78.37% accuracy on the test dataset.



The recall for PNEUMONIA was 96.41%, which indicates that the model identified most of the actual pneumonia images.



However, the recall for NORMAL images was 48.29%. This means that some normal images were incorrectly classified as pneumonia.



The validation accuracy was higher than the test accuracy. This difference suggests that the model's performance on validation images did not fully represent its performance on unseen test images.



The results show that the model learned useful image patterns, but its classification performance still needs improvement.



&#x20;**8. Conclusion**



In this project, a CNN was successfully developed and trained to classify pediatric chest X-ray images into NORMAL and PNEUMONIA categories.



The model achieved 78.37% test accuracy after five training epochs.



This project demonstrates how deep learning and CNNs can be applied to medical image classification. However, the model is an educational project and must not be used for actual medical diagnosis.



&#x20;**9. Files Included**



\- cnn\_pneumonia\_completed.ipynb: Complete notebook containing preprocessing, model development, training, testing, and visualizations.

\- cnn\_pneumonia.pth: Saved trained CNN model.

\- train/, test/, val/: Dataset folders, if included locally.



&#x20;**10. Tools and Technologies**



\- Python

\- Google Colab

\- PyTorch

\- Torchvision

\- NumPy

\- Matplotlib

\- Scikit-learn

