
# A PROJECT REPORT

## On

# Comparative Analysis of Deep Learning and Machine Learning Approaches for Car License Plate Detection and Mobile Phone Surface Defect Classification

## Submitted to
### KIIT Deemed to be University

### In Partial Fulfilment of the Requirement for the Award of
## BACHELOR'S DEGREE IN COMPUTER SCIENCE AND ENGINEERING

**BY**

Aadi Pathak — 22053420
Anushka Panda — 22053

**Under the guidance of**
Dr. Mahendra Kumar Gourisaria
Assistant Professor [II]

---

### SCHOOL OF COMPUTER ENGINEERING
### KALINGA INSTITUTE OF INDUSTRIAL TECHNOLOGY
### BHUBANESWAR, ODISHA – 751024

**Session: 2024-2025**

---

\newpage

## CERTIFICATE

This is to certify that the project entitled **"Comparative Analysis of Deep Learning and Machine Learning Approaches for Car License Plate Detection and Mobile Phone Surface Defect Classification"**

Submitted by:

- Aadi Pathak — 22053420
- Anushka Panda — 22053

is a record of bonafide work carried out by them, in the partial fulfilment of the requirement for the award of Degree of Bachelor of Computer Science & Engineering at KIIT Deemed to be University, Bhubaneswar. This work is done during year 2024–2025, under our guidance.

Date: __ / __ / ____

---

Dr. Mahendra Kumar Gourisaria
Assistant Professor [II]
Project Guide

---

\newpage

## DECLARATION

We do hereby declare that this report entitled **"Comparative Analysis of Deep Learning and Machine Learning Approaches for Car License Plate Detection and Mobile Phone Surface Defect Classification"**, submitted by Aadi Pathak (22053420) and Anushka Panda (22053), submitted in partial fulfilment of the requirement for the award of degree of B.Tech. of Technology in Computer Science and Engineering at School of Computer Engineering, Kalinga Institute of Industrial Technology (KIIT), Deemed to be University, Bhubaneswar is our own and has not been submitted to any other institute.

Aadi Pathak — Roll No.: 22053420
Anushka Panda — Roll No.: 22053

---

\newpage

## Acknowledgements

We wish to extend our heartfelt thanks to our supervisor, Dr. Mahendra Kumar Gourisaria, whose guidance, expertise, and steadfast support were instrumental in the successful completion of this project. Their valuable feedback and motivation greatly helped our learning journey.

We are also deeply grateful to our fellow team members for their dedication, collaborative spirit, and the unique skillsets each brought to the table. Working alongside such talented individuals was a privilege, and their contributions were very important to the project's success.

Furthermore, we extend our appreciation to our founder sir, Dr. Achyuta Samanta for furnishing the essential resources and facilities that allowed us to carry out this research efficiently.

Ultimately, we appreciate the unwavering understanding, support, and encouragement from our families and friends during this journey. Additionally, we extend gratitude to all individuals who provided valuable feedback and suggestions, as their contributions influenced our work directly or indirectly.

Thank you to everyone who believed in us and supported our endeavours.

Sincerely,

Aadi Pathak — 22053420
Anushka Panda — 22053

---

\newpage

## Abstract

This project consists of two research studies, namely – "Comparative Analysis of Machine Learning and Deep Learning Approaches for Automatic License Plate Detection in Vehicle Images" and "A Comparative Study of Deep Learning Architectures for Automated Mobile Phone Surface Defect Classification".

The first study addresses the growing need for automatic license plate detection, a key component in intelligent transportation systems used for traffic monitoring, toll collection, parking management, and security surveillance. Manual vehicle identification methods are slow and error-prone, so automated approaches are needed. This study compares ten different models across three categories: YOLO-based object detection models (YOLOv8n, YOLOv11n, YOLOv11s), traditional machine learning classifiers with DINOv2 Vision Transformer features (SVM, Random Forest, XGBoost, LightGBM), and deep convolutional neural networks (Custom CNN, VGG16, ResNet50). Using a dataset of 433 annotated vehicle images, the study found that YOLOv11n achieved the highest mean Average Precision (mAP50) of 0.996, while SVM with Vision Transformer features achieved the best classification accuracy of 0.964. These results provide practical guidance for choosing the right model based on the deployment needs.

The second study focuses on surface defect classification in mobile phone manufacturing. Defects like oil marks, scratches, and stains on phone screens must be caught during production to maintain quality standards. Manual inspection is slow, inconsistent, and affected by human fatigue. This study compares ten deep learning models: four CNNs (VGG16, ResNet50, MobileNetV2, EfficientNet-B0), three vision transformers (DeiT-Small, Swin Transformer Tiny, DINOv2-Small), one modern CNN (ConvNeXt-Tiny), and two hybrid models (CNN Ensemble and DINOv2+XGBoost). All models used frozen pretrained features cached with FAISS and lightweight MLP classifier heads with SMOTE oversampling. DeiT-Small achieved the best performance with 99.45% accuracy, misclassifying only one out of 183 test images. All ten models exceeded 96% accuracy, showing that transfer learning with modern pretrained models works very well even on small datasets and CPU hardware.

**Keywords:** License Plate Detection, Mobile Phone Defect Detection, Transfer Learning, Vision Transformers, YOLO, Convolutional Neural Networks, FAISS, SMOTE, Image Classification, Object Detection

---

\newpage

## Table of Contents

| Sl.No | Topic | Page |
|-------|-------|------|
| 1 | **Chapter 1: Introduction** | |
| | 1.1 Machine Learning | |
| | 1.2 Car License Plate Detection | |
| | 1.3 Mobile Phone Surface Defect Classification | |
| 2 | **Chapter 2: Basic Concepts** | |
| | 2.1 The Study of Machine Learning | |
| | 2.1.1 Regression | |
| | 2.1.2 Classification | |
| | 2.2 Theory | |
| | 2.2.1 Object Detection | |
| | 2.2.2 Transfer Learning | |
| | 2.2.3 Feature Extraction and Dimensionality Reduction | |
| 3 | **Chapter 3: Literature Review** | |
| | 3.1 Literature Review for Car License Plate Detection | |
| | 3.2 Literature Review for Mobile Phone Defect Classification | |
| 4 | **Chapter 4: Project Analysis** | |
| | 4.1 Analysis of Car License Plate Detection | |
| | 4.2 Analysis of Mobile Phone Defect Classification | |
| 5 | **Chapter 5: Implementation** | |
| | 5.1 Car License Plate Detection | |
| | 5.1.1 Dataset Used | |
| | 5.1.2 Data Preprocessing | |
| | 5.1.3 Data Splitting | |
| | 5.1.4 Model Workflow | |
| | 5.2 Mobile Phone Defect Classification | |
| | 5.2.1 Dataset Used | |
| | 5.2.2 Data Preprocessing | |
| | 5.2.3 Data Splitting | |
| | 5.2.4 Model Workflow | |
| 6 | **Chapter 6: Results and Discussion** | |
| | 6.1 Results of Car License Plate Detection | |
| | 6.2 Results of Mobile Phone Defect Classification | |
| | 6.3 Discussion | |
| 7 | **Chapter 7: Conclusion and Future Work** | |
| | 7.1 Conclusion | |
| | 7.2 Future Work | |
| 8 | **Chapter 8: Bibliography** | |
| 9 | **Chapter 9: Individual Contribution** | |

---

\newpage

## List of Figures

| Sl.No | Topic |
|-------|-------|
| 1 | Machine Learning Life Cycle |
| 2 | Applications of License Plate Detection |
| 3 | Types of Surface Defects on Mobile Phones |
| 4 | Types of Machine Learning |
| 5 | Two Fundamental Types of Supervised ML Algorithms |
| 6 | YOLO Object Detection Pipeline |
| 7 | Transfer Learning Concept Diagram |
| 8 | Workflow Representation for Car Plate Detection |
| 9 | Workflow Representation for Mobile Phone Defect Classification |
| 10 | Dataset Distribution for Car Plate Detection |
| 11 | Class Distribution for Mobile Phone Defect Dataset |
| 12 | Sample Images from Car Plate Dataset |
| 13 | Sample Defect Images (Good, Oil, Scratch, Stain) |
| 14 | Bounding Box Size Distribution for License Plates |
| 15 | Correlation Matrix of PCA Components (Car Plate) |
| 16 | Pixel-Level Inter-Class Correlation Matrix (Mobile Defect) |
| 17 | YOLO Model Comparison Chart (mAP50) |
| 18 | Traditional ML Classifier Comparison (Car Plate) |
| 19 | Deep Learning Model Comparison (Car Plate) |
| 20 | Comprehensive Model Comparison Bar Chart (Mobile Defect) |
| 21 | DeiT-Small Confusion Matrix |
| 22 | Performance Heatmap — All Models vs All Metrics (Mobile Defect) |
| 23 | Radar Chart — Top 5 Models (Mobile Defect) |
| 24 | Accuracy vs Training Time Comparison (Both Projects) |
| 25 | Overall Performance Summary Across Both Projects |

---

## List of Tables

| Sl.No | Topic |
|-------|-------|
| 1 | Comprehensive Model Performance Summary (Car Plate Detection) |
| 2 | Detailed Performance Metrics by Category (Car Plate Detection) |
| 3 | Comprehensive Model Comparison (Mobile Phone Defect Classification) |
| 4 | Dataset Statistics for Both Projects |
| 5 | Hyperparameter Configurations for YOLO Models |
| 6 | Combined Performance Overview Across Both Studies |

---

\newpage

# Chapter 1
# Introduction

## 1.1 Machine Learning

Machine learning is a branch of artificial intelligence where computers learn from data to make predictions or decisions without being told exactly what to do for every situation. Instead of writing step-by-step rules for every possible case, we show the computer lots of examples and let it figure out the patterns on its own. This idea has changed how we solve problems in almost every field, from healthcare to transportation to manufacturing.

The machine learning life cycle starts with collecting data. Industries gather large amounts of data from cameras, sensors, transaction records, and other sources. This raw data is like the raw material that the whole process depends on. Good quality data collection makes sure that the machine learning models have solid information to learn from.

Once data is collected, it needs to be cleaned up and prepared. This step involves handling missing values, removing outliers, and putting everything into a consistent format. Data preparation is extremely important because poorly prepared data usually leads to bad predictions. This step also includes feature engineering, where new variables are created to better describe the problem that the algorithm needs to solve.

After the data is ready, we need to choose which machine learning model to use. The choice depends on what kind of problem we are trying to solve. For example, if we want to find where objects are in an image, we might use an object detection model like YOLO. If we want to sort images into categories, we would use a classification algorithm. The type of model also depends on the kind of data we have and how much computing power is available.

Training the model means feeding it data so it can learn the patterns and relationships in that data. During training, the model adjusts its internal settings to reduce errors in its predictions. This can take a lot of computing power and time depending on how complex the model is and how much data is being used. Once training is done, the model can start making predictions on new data it has never seen before.

After training, we tune the model by adjusting its settings, called hyperparameters, to get the best possible performance. Things like learning rate, tree depth, or number of layers can make a big difference. Techniques like grid search or random search help find the best combination of these settings. Proper tuning helps the model work well on new data and not just memorize the training examples.

Finally, the trained model is tested on a completely separate set of data that it has never seen during training. This testing step tells us how the model will actually perform in real-world conditions. We measure its performance using metrics such as accuracy, precision, recall, and F1-score. If the performance is good enough, the model gets deployed into a real system where it can make predictions on incoming data continuously.

The recent explosion in machine learning has been driven by three main factors. First, there is a lot more data available today than ever before, from images and videos to text and sensor readings. Second, computing hardware has become much more powerful, especially with GPUs that can process many calculations at the same time. Third, new and better algorithms have been developed, like deep convolutional neural networks for image tasks and transformer models that can understand relationships across entire images or documents.

In this project, we apply machine learning techniques to two different real-world problems: detecting license plates on vehicles and classifying surface defects on mobile phone screens. Both problems involve working with images, but they require different approaches and models. By studying both problems together, we can understand how machine learning adapts to different tasks and which models work best for each situation.

*[Figure 1: Machine Learning Life Cycle]*

---

## 1.2 Car License Plate Detection

Automatic license plate detection has become an essential part of modern intelligent transportation systems. With the rapid growth of vehicle populations around the world, the need for automated vehicle identification has gone up significantly. License plate detection is used in many everyday applications including parking management, traffic violation monitoring, toll collection on highways, and security surveillance systems. The traditional way of identifying vehicles — having a human read and record the plate number — is slow, tiring, and prone to mistakes. That is why automated solutions are becoming more and more necessary.

The challenge with license plate detection is that real-world conditions are highly variable. Images can be taken under bright sunlight or dim streetlights. The camera angle can be straight-on or tilted to the side. Plates can be partially hidden behind other vehicles or covered in dirt. Rain, fog, and motion blur from fast-moving cars add more difficulty. Plates also come in different sizes, colours, and designs depending on the country or region. All of these factors mean that a detection system needs to be robust enough to handle many different situations and still give accurate results.

Deep learning and computer vision technologies have made great progress over the past decade in solving these kinds of problems. Earlier methods relied on hand-designed features and simple classifiers, which often struggled with the variability of real-world images. The arrival of convolutional neural networks changed the game by allowing models to automatically learn useful features directly from raw image data. Modern frameworks like YOLO (You Only Look Once) have pushed things even further by providing real-time detection with high accuracy.

Our study evaluates ten different models for license plate detection, covering three distinct approaches: YOLO-based object detection (YOLOv8n, YOLOv11n, YOLOv11s), traditional machine learning classifiers combined with DINOv2 Vision Transformer features (SVM, Random Forest, XGBoost, LightGBM), and deep convolutional neural networks with transfer learning (Custom CNN, VGG16, ResNet50). We used a publicly available dataset of 433 annotated vehicle images from Kaggle and tested all models under the same conditions for a fair comparison.

*[Figure 2: Applications of License Plate Detection]*

---

## 1.3 Mobile Phone Surface Defect Classification

The global smartphone market produces billions of devices every year across factories worldwide. With such massive production volumes, making sure that each device meets visual quality standards is a serious engineering challenge. Even a small percentage of defective units reaching consumers can hurt a brand's reputation and increase return rates. So reliable quality inspection systems are needed at every stage of manufacturing.

Surface defects on mobile phone screens are among the most common quality problems found during production. These defects include oil residue from handling during assembly, scratches from contact with hard surfaces, and stains from chemical processes or environmental contamination. Each defect type looks different. Oil marks tend to appear as slightly see-through, smudgy patches. Scratches show up as thin, elongated lines with sharp edges. Stains look like irregular discoloured patches on the screen. A good unit, on the other hand, has a clean and even appearance.

Traditionally, trained human inspectors perform visual quality checks on production lines. An inspector picks up each device, looks at the screen under controlled lighting, and decides whether the unit passes or fails. This approach has several well-known problems. It is slow — a human can only check a fixed number of devices per hour. It is subjective — two inspectors might disagree on whether a faint oil mark counts as a defect. And it is tiring — after several hours of repetitive visual work, an inspector's accuracy drops because of fatigue. These problems make manual inspection neither scalable nor fully reliable for modern high-volume manufacturing.

Computer vision and deep learning offer a promising alternative. The idea is to train a model on labelled images of defective and non-defective surfaces so that it learns to tell the difference automatically. Once trained, the system can classify new images in a fraction of a second, working consistently without getting tired.

Our study compares ten deep learning models for four-class classification (good, oil, scratch, stain) on a dataset of 1,220 mobile phone screen images from Kaggle. The models include four traditional CNNs (VGG16, ResNet50, MobileNetV2, EfficientNet-B0), three vision transformers (DeiT-Small, Swin Transformer Tiny, DINOv2-Small), one modern CNN (ConvNeXt-Tiny), and two hybrid approaches (CNN Ensemble and DINOv2+XGBoost). All models used frozen pretrained features cached with FAISS for efficiency, and SMOTE oversampling was used to handle class imbalance.

*[Figure 3: Types of Surface Defects on Mobile Phones — Good, Oil, Scratch, Stain]*

---

\newpage

# Chapter 2
# Basic Concepts

The field of machine learning traces its origins to the late 1950s, when computer scientist Arthur Samuel first imagined a system where computers could learn from data without being explicitly programmed for every task. Since then, machine learning has grown into one of the most active areas of computer science, with applications in nearly every industry. At its core, machine learning works by having a computer study a collection of data — past events, observations, images, or measurements — and discover patterns hidden within that data. These patterns are then used to make predictions about new, previously unseen situations.

The standard machine learning process works like this: first, a model is trained on a set of data, absorbing the knowledge contained in it. Then the trained model is tested on completely new data that it has never encountered before, to see how well it can actually predict outcomes in the real world. This cycle of training and testing is repeated and refined until the model performs well enough for the task at hand.

Machine learning finds use in a huge number of areas. In healthcare, it helps predict diseases and analyse medical images. In finance, it detects fraud and predicts market trends. In manufacturing, it automates quality control and identifies defective products. In transportation, it powers self-driving vehicles and smart traffic management. The two projects in this report — license plate detection and mobile phone defect classification — are both practical examples of how machine learning is applied to solve real-world image analysis problems.

---

## 2.1 The Study of Machine Learning

Machine learning algorithms explore large datasets to find patterns and relationships that are not immediately obvious to humans. Think of it like a diligent student going through a massive library of information, carefully examining every detail, and slowly building an understanding of what connects different pieces of data together. Once these patterns are found, the algorithm can use them to make predictions about things it has not seen before.

The training phase is absolutely essential. The more relevant data the model sees, the better it gets at making predictions. It is similar to a student preparing for an exam — the more practice problems they work through, the better prepared they are. But training alone is not enough. The model must also be tested on new data to make sure it has actually learned general patterns and not just memorized the training examples. This combination of training and testing, repeated iteratively, is what makes machine learning work.

### 2.1.1 Regression

Regression is a type of machine learning task where the goal is to predict a continuous numerical value. For example, predicting the price of a house based on its size, location, and number of rooms is a regression problem. The algorithm looks at the relationships between input features (like square footage) and the output value (the price) and finds a mathematical formula that best fits the data.

There are several types of regression. Linear regression works best when the relationship between variables follows a straight line. Polynomial regression handles more complex curved relationships by using higher-order equations. Logistic regression, despite its name, is actually used for classification tasks — it estimates the probability of one outcome over another based on various factors.

Common regression algorithms include:
- Linear Regression
- Polynomial Regression
- Decision Tree Regression
- Bayesian Linear Regression
- Support Vector Regression
- KNN Algorithm

In our projects, regression concepts are relevant when predicting bounding box coordinates for license plate localization, where the model needs to output continuous values for the plate's position and size in the image.

### 2.1.2 Classification

Classification is a machine learning task where the goal is to sort data items into predefined groups or categories based on their characteristics. Unlike regression which outputs a number, classification outputs a label — for example, "defective" or "not defective", or "oil", "scratch", "stain", or "good".

Classification algorithms learn from labelled training data to figure out the boundaries that separate different classes. The main strength of these algorithms is their ability to take what they learned from training examples and correctly categorize new, unseen examples. In simple words, a classification model first studies many solved examples, then tries to make the best decision when a new sample comes in. If the training data is clear and balanced, the model usually gives strong results in real-world use.

There are many different classification algorithms, and each one has a different style of learning. Logistic Regression works well for two-class problems and gives probability-based outputs, so it is useful when we need confidence along with prediction. Decision Trees split data through simple rule-based steps, which makes them easy to explain, though they may overfit if the data is noisy. Random Forest and Gradient Boosting improve tree-based learning by combining many trees, where Random Forest uses voting from independent trees and Gradient Boosting improves one stage at a time by correcting earlier errors.

Support Vector Machines (SVM) create a strong separating boundary between classes and often perform very well in high-dimensional feature spaces. Convolutional Neural Networks (CNNs) are deep models designed for image data, and they learn visual patterns step by step, from edges to textures to complete objects. Vision Transformers are newer models that use attention to connect information across the whole image at once, so they can capture global structure better in many cases. Because different problems have different data behavior, model selection is always task-specific.

In our first project, we use classification to categorise license plates into size-based classes using various ML classifiers. In our second project, we perform four-class classification to identify different types of surface defects on mobile phone screens.

Building a good classification model usually follows a clear sequence of steps. First, data preprocessing is done to clean data, remove errors, and standardize format. Next, feature engineering is applied to select useful inputs or create new features that represent the problem better. After that, model selection is done by trying suitable algorithms for the task and comparing their behavior. Finally, training and evaluation are carried out using metrics such as accuracy, precision, recall, and F1-score so that both overall performance and class-wise behavior are understood properly.

*[Figure 4: Types of Machine Learning]*

*[Figure 5: Two Fundamental Types of Supervised ML Algorithms]*

---

## 2.2 Theory

Both projects in this work rely on a combination of modern deep learning and classical machine learning. The license plate study uses both object detection and classification tracks, while the mobile defect study focuses on feature-based multi-class classification using several backbone families. This section explains the key technical ideas behind each model group and clarifies why these choices were suitable for the two problem statements.

### 2.2.1 Object Detection with YOLO Family

Object detection is different from plain image classification because it must solve two tasks at the same time: identifying what object is present and locating where it appears in the image. In our first project, this requirement is critical because the system must detect license plate position precisely before any downstream step. For this reason, we used the YOLO family, which is a one-stage detector designed for high speed and high accuracy.

The YOLO pipeline has three functional stages. First, the backbone extracts hierarchical image features from low-level edges to high-level object shapes. Second, the neck merges features from multiple scales so that both small and large objects remain detectable. Third, the detection head predicts box coordinates, object confidence, and class scores. This multi-scale flow is especially important in traffic imagery, where license plate size changes strongly with distance, camera height, and perspective.

In this work, YOLOv8n, YOLOv11n, and YOLOv11s were evaluated. The nano variants were useful for computational efficiency, while the small variant increased model capacity for potentially better representation of difficult cases such as occlusion, blur, and low-light scenes. By comparing these versions under consistent settings, we measured the practical speed-accuracy trade-off for real deployment scenarios.

### 2.2.2 Deep Convolutional Neural Networks

Convolutional neural networks (CNNs) remain one of the strongest model families for image analysis. Their core idea is local receptive learning: small filters move across an image and detect repeated visual structures such as lines, corners, textures, and object parts. As depth increases, these local structures combine into higher-level semantic representations.

In the license plate study, we used VGG16, ResNet50, and a Custom CNN. VGG16 provides a stable, simple architecture with stacked convolution blocks. ResNet50 adds residual connections, which reduce optimization difficulty in deeper networks and improve gradient flow. The custom CNN acted as a from-scratch baseline to measure how much benefit comes from transfer learning. The observed difference between transfer models and the custom baseline directly supports the role of pretrained visual priors in small and medium datasets.

In the mobile defect study, additional CNN backbones were used, including MobileNetV2, EfficientNet-B0, and ConvNeXt-Tiny. MobileNetV2 is optimized for lightweight inference through inverted residual and depthwise separable operations. EfficientNet-B0 balances network depth, width, and resolution through compound scaling. ConvNeXt modernizes CNN design and narrows the historical gap between convolutional and transformer-style models.

### 2.2.3 Vision Transformers and Foundation Features

Vision transformers process images using patch-based tokenization and self-attention rather than only local convolution. This allows the model to capture long-range dependencies across the entire image, which is useful when defect patterns are distributed or when subtle contrast relationships matter.

We used DeiT-Small and Swin Transformer Tiny as transformer backbones in the mobile defect project. DeiT is known for data-efficient transformer training and strong representation quality at moderate model size. Swin uses shifted-window attention, reducing computational complexity while preserving cross-region context. We also used DINOv2-Small, a self-supervised foundation model trained at very large scale without manual labels. DINOv2 features were central in both projects: they were used in classical ML classification for license plate analysis and in hybrid configurations for defect detection experiments.

### 2.2.4 Transfer Learning Strategy

Transfer learning was a core design principle in both papers. Instead of fully training large models from random initialization, we reused models pretrained on ImageNet or large self-supervised corpora. The lower and mid-level layers of these models already capture generic visual structures that are transferable to industrial and transportation image tasks.

The practical advantages are substantial: faster convergence, lower risk of overfitting, reduced compute requirements, and stronger performance on limited data. In our implementation, some models were fine-tuned partially, while others were kept frozen and used as fixed feature extractors. This provided a controlled comparison between representation power and training cost.

### 2.2.5 Classical Machine Learning Classifiers on Deep Features

Classical machine learning models remain relevant when paired with high-quality deep features. In the license plate project, SVM, Random Forest, XGBoost, and LightGBM were trained on DINOv2-derived embeddings. This hybrid design separates representation learning from decision modeling, making experimentation fast and interpretable.

SVM is effective in high-dimensional spaces and often produces strong margins between classes. Random Forest improves robustness through ensemble voting over decorrelated trees. XGBoost and LightGBM are gradient-boosting frameworks that model complex nonlinear boundaries efficiently, often with excellent tabular performance. Comparing these four models helped identify which decision mechanism best uses transformer-level features for the given task.

### 2.2.6 Feature Extraction, Compression, and Caching

Feature extraction converts each image into a compact numeric vector that carries task-relevant information. For our experiments, backbone outputs ranged from hundreds to several thousand dimensions. Such vectors are richer than handcrafted descriptors and easier to reuse across model families.

To control dimensionality and reduce redundancy, Principal Component Analysis (PCA) was applied. PCA projects features onto orthogonal components with maximum explained variance, reducing memory and training time while retaining most useful structure. This was critical in both studies, especially in hybrid feature fusion where raw dimensionality became very large.

For the mobile defect pipeline, FAISS-based caching was used to store extracted features. This avoided repeated forward passes through heavy backbones during classifier sweeps and hyperparameter tuning. As a result, model comparison became reproducible and computationally practical even with multiple architectures.

### 2.2.7 Class Imbalance Handling and Training Stability

The mobile defect dataset includes a strong class imbalance, particularly for the good class. Imbalance can bias optimization toward majority classes and distort macro-level metrics. To mitigate this, SMOTE was applied in feature space, generating synthetic minority samples from nearest-neighbor interpolation rather than direct duplication.

In addition, weighted sampling and controlled early stopping were used to stabilize learning. Together, these techniques improved minority-class sensitivity without changing the underlying evaluation protocol. This was important for maintaining fairness in cross-model comparison and for ensuring that high accuracy did not come at the cost of minority-class collapse.

---

\newpage

# Chapter 3
# Literature Review

## 3.1 Literature Review for Car License Plate Detection

Recent progress in license plate detection has been mainly driven by improvements in deep learning, especially YOLO-based approaches. Below we review eleven important studies that show how the field has evolved.

**YOLOv10 for Real-Time License Plate Detection [1]:** This work uses YOLOv10 for license plate detection and recognition in challenging conditions like varying weather and lighting. The system includes OCR for accurate character extraction and supports real-time video processing. Testing on benchmark datasets showed high detection accuracy, with the lightweight architecture being suitable for traffic monitoring.

**Automated Parking System with ANPR [2]:** This study presents an automated parking system using ANPR technology with OpenCV and YOLOv10 for plate recognition, combined with EasyOCR for character extraction. The system achieved 97% accuracy in daylight conditions. However, performance was limited in low-light situations.

**YOLO-SLD: Improved YOLOv7 with SimAM [3]:** This research proposes YOLO-SLD, an enhanced YOLOv7 model using the SimAM attention module for license plate detection in complex conditions. The model achieved 98.91% mAP@0.5 on the CCPD dataset, with notably better performance in dark and low-light conditions (96.7% vs 93.5% for original YOLOv7). SimAM also reduced model parameters by 1.2 million.

**Integrated Vehicle Identification System [4]:** This study combines vehicle detection with plate recognition, achieving 97.5% accuracy using MobileNet-V2, YOLOx, and YOLOv4-tiny with Paddle OCR. Testing with 1000 images under fog, rain, and low light showed strong robustness.

**YOLOv5 vs YOLOv8 Comparative Analysis [5]:** This work compares YOLOv5 and YOLOv8 for vehicle and plate detection. Results showed YOLOv8 slightly outperformed YOLOv5 with 97.98% accuracy and 97.19% precision, while needing less training time.

**DPOD-NET for Deformed License Plates [6]:** The proposed lightweight DPOD-NET handles tilted and distorted plates by detecting corner points for geometric correction. The LPWing loss function helps optimise small prediction errors, achieving high accuracy with low computational cost.

**Smart Car Plate Recognition with Tesseract AI [7]:** This system uses Tesseract OCR for automated vehicle access control. The approach includes image preprocessing such as grayscale conversion and brightness adjustment to improve OCR accuracy.

**IYOLOv5m-LPRNet Model [8]:** This research proposes an improved YOLOv5m combined with LPRNet, achieving 99.49% recognition accuracy and 98.79% recall rate. The system works well in front, tilted, night, and strong light conditions.

**YOLOv3 for Iranian License Plates [9]:** This system uses two fine-tuned YOLOv3 models for plate detection and Persian character recognition, achieving 95.05% end-to-end accuracy with 119.73ms average processing time per image.

**Compressed Domain License Plate Detection [10]:** This study detects plates directly on compressed video without full decompression, saving significant computation. The method achieves over 30% inference time savings while maintaining similar accuracy to standard approaches.

**Multinational ALPR System [11]:** This research addresses the limitation of country-specific plate recognition by proposing a system that works across multiple countries. Tested on plates from five countries plus 17 additional ones, it achieves approximately 42ms processing time per image.

### Summary Table: Literature Review for Car Plate Detection

| Study | Model/Method | Accuracy/mAP | Key Innovation |
|-------|-------------|-------------|----------------|
| [1] YOLOv10 LPDR | YOLOv10 + OCR | High (benchmark) | Real-time video, weather-robust |
| [2] Parking System | YOLOv10 + EasyOCR | 97% | Integrated booking + payment |
| [3] YOLO-SLD | YOLOv7 + SimAM | 98.91% mAP | Parameter-free attention |
| [4] Vehicle + ANPR | YOLOx + YOLOv4-tiny | 97.5% | Combined vehicle/plate ID |
| [5] YOLO Comparison | YOLOv8 vs YOLOv5 | 97.98% | Lower training time |
| [6] DPOD-NET | Corner detection | Superior | Geometric distortion correction |
| [7] Tesseract System | Tesseract OCR | Not specified | No server required |
| [8] IYOLOv5m-LPRNet | YOLOv5m + LPRNet | 99.49% | Scene-robust recognition |
| [9] Iranian Plates | YOLOv3 (dual) | 95.05% | Persian character support |
| [10] Compressed Domain | YOLOv3 Tiny on HEVC | SOTA-level | 100x less data needed |
| [11] Multinational ALPR | Tiny YOLOv3 + YOLOv3-SPP | 42ms/image | Cross-country support |

The literature clearly shows a trend towards YOLO-based architectures for license plate detection, with recent versions achieving over 97% accuracy. Key innovations include attention mechanisms, geometric correction, specialized OCR engines, and compressed domain processing. However, challenges remain in low-light conditions and handling diverse plate formats across regions.

---

## 3.2 Literature Review for Mobile Phone Defect Classification

Deep learning based defect detection has been studied widely in manufacturing research. Below we review the key directions and findings from existing work.

Early defect detection methods relied on hand-crafted feature descriptors such as Histogram of Oriented Gradients (HOG) and Local Binary Patterns (LBP) combined with classifiers like Support Vector Machines. While these methods achieved reasonable accuracy on simple defect types, they struggled with more complex or subtle visual patterns and required significant manual feature engineering [12].

With the rise of convolutional neural networks, several studies applied models like VGG, ResNet, and Inception to surface defect classification on metal, fabric, and glass surfaces. These studies generally showed that CNNs could outperform traditional methods by a significant margin, especially when transfer learning from ImageNet was used. For example, studies on the NEU steel surface defect dataset showed that ResNet50 with transfer learning could achieve over 98% accuracy on six defect classes [13].

More recently, vision transformers have been explored for defect detection. DeiT and Swin Transformer have been applied to industrial inspection with promising results, often matching or beating CNN performance while offering better interpretability through attention maps. Self-supervised foundation models like DINOv2 have also attracted interest because they produce general-purpose visual features without needing labelled data during pretraining, making them useful when labelled defect samples are scarce [14].

Hybrid approaches that combine features from multiple models or pair deep features with traditional classifiers like XGBoost have also been investigated. The idea is that different architectures capture different aspects of visual information, and combining them can improve overall robustness. Feature-level fusion, where feature vectors from multiple backbones are concatenated before classification, is one of the simplest and most commonly used fusion strategies [15].

Despite this growing body of work, comprehensive studies that compare a large number of architectures including both CNNs and transformers on the same mobile phone defect dataset under identical conditions remain limited. Our study aims to fill that gap with a fair and thorough comparison across ten models.

---

\newpage

# Chapter 4
# Project Analysis

## 4.1 Analysis of Car License Plate Detection

The license plate detection project was designed to compare three fundamentally different approaches to the same problem, so that we could clearly understand which type of model works best and under what conditions. The first approach used YOLO object detection models (YOLOv8n, YOLOv11n, and YOLOv11s), which solve the complete localization task by finding the exact plate region and drawing a tight bounding box around it. YOLO works in a single forward pass, so it is fast and practical for real-time use. We selected different YOLO variants to see how newer architecture changes affect performance, where YOLOv8n gives high speed, YOLOv11n gives stronger feature fusion, and YOLOv11s gives larger capacity.

The second approach followed a hybrid machine learning pipeline where DINOv2, a self-supervised Vision Transformer, was used as a feature extractor and the extracted vectors were passed to classical classifiers such as SVM, Random Forest, XGBoost, and LightGBM. In this path, features were reduced from 384 to 128 dimensions using PCA and then standardized before classification, which made training stable and efficient. The third approach used deep learning classification with transfer learning through VGG16 and ResNet50, along with a Custom CNN trained from scratch as a baseline. In VGG16 and ResNet50, pretrained ImageNet knowledge was reused and only the final layers were retrained. Overall, the project workflow used the same train-validation-test split for all models and systematic hyperparameter tuning so the comparison remained fair and technically reliable.

*[Figure 8: Workflow Representation for Car Plate Detection]*

---

## 4.2 Analysis of Mobile Phone Defect Classification

The mobile defect classification project was built around a feature extraction and caching pipeline so that ten different models could be compared quickly and consistently without repeating heavy computation. We loaded eight pretrained backbone networks, namely VGG16, ResNet50, MobileNetV2, EfficientNet-B0, DeiT-Small, Swin Transformer Tiny, DINOv2-Small, and ConvNeXt-Tiny, and kept all backbone weights frozen. Each image was passed through each backbone to get feature vectors, and those features were stored to disk using FAISS and NumPy files. This one-time caching made the entire experimentation process much faster because classifier training could start directly from saved features.

For each backbone, we trained a two-layer MLP classifier using batch normalization, ReLU activation, dropout, Adam optimization, cosine annealing scheduler, and early stopping. Since the good class had only 20 images while each defect class had 400 images, class imbalance was handled by applying SMOTE in feature space and by using a WeightedRandomSampler during training. We also tested two hybrid models to check if feature fusion gives extra benefit. In the first hybrid setup, features from ResNet50, VGG16, and MobileNetV2 were concatenated and compressed with PCA before classification, while in the second setup DINOv2 features were classified through XGBoost instead of MLP. This full design gave a fair and practical benchmark across different architecture families.

*[Figure 9: Workflow Representation for Mobile Phone Defect Classification]*

---

\newpage

# Chapter 5
# Implementation

## 5.1 Car License Plate Detection

### 5.1.1 Dataset Used

The experimental evaluation used the publicly available Car Plate Detection dataset from Kaggle. The dataset consists of 433 high-resolution vehicle images with corresponding XML annotation files in Pascal VOC format. Each image contains at least one visible license plate with precise bounding box annotations, including four coordinate points (xmin, ymin, xmax, ymax) defining the rectangular region of the plate. The images have an average resolution of 425 by 292 pixels, and the license plate regions average 103 by 37 pixels. All images are PNG format with 3-channel RGB colour information.

**Table: Dataset Composition and Split Distribution**

| Split | Number of Images | Percentage |
|-------|-----------------|------------|
| Training | 276 | 63.7% |
| Validation | 70 | 16.2% |
| Test | 87 | 20.1% |
| **Total** | **433** | **100%** |

**Table: Bounding Box Statistics**

| Metric | Min | Median | Max | Mean |
|--------|-----|--------|-----|------|
| Width (px) | 9 | 81 | 486 | 103.0 |
| Height (px) | 5 | 29 | 240 | 36.8 |
| Area (px²) | 45 | 2,574 | 116,640 | 5,592 |
| Aspect Ratio | 0.21 | 2.86 | 97.2 | 3.45 |

*[Figure 10: Dataset Distribution for Car Plate Detection]*

*[Figure 12: Sample Images from Car Plate Dataset]*

*[Figure 14: Bounding Box Size Distribution for License Plates]*

### 5.1.2 Data Preprocessing

The preprocessing was designed to standardise input data while preserving the essential visual information. For YOLO models, we converted the Pascal VOC XML annotations to YOLO format, where bounding box coordinates are normalised relative to image dimensions and represented as centre coordinates with width and height, all scaled to the range [0, 1].

For the deep learning and classification models using PyTorch, we applied a standard transformation pipeline: resizing images to 256 by 256 pixels, centre cropping to 224 by 224 pixels to match pretrained model requirements, converting to tensor format, and normalising using ImageNet mean ([0.485, 0.456, 0.406]) and standard deviation ([0.229, 0.224, 0.225]) values. Data augmentation was applied to the training set, including random horizontal flips, random cropping, and colour jittering to improve generalisation.

### 5.1.3 Data Splitting

The dataset was divided using a three-way split: 276 images (63.7%) for training, 70 images (16.2%) for validation, and 87 images (20.1%) for testing. The splitting used stratified random sampling based on bounding box areas to maintain balanced representation across different license plate sizes. The random seed was fixed at 42 for reproducibility. All models used identical splits with no overlap between subsets.

### 5.1.4 Model Workflow

The project ran through three parallel experimental tracks so that object detection models, classical machine learning models, and deep learning transfer learning models could be compared in one unified pipeline. In the first track, we converted XML annotations to YOLO format, arranged the dataset into train, validation, and test folders, initialized pretrained YOLOv8n, YOLOv11n, and YOLOv11s models, and fine-tuned them using validation-based early stopping. The key setup used 416x416 images, batch size 8 for YOLOv8n and YOLOv11n (and 4 for YOLOv11s), up to 50 epochs, learning rate 0.01, momentum 0.937, and weight decay 0.0005.

In the second track, we extracted 384-dimensional DINOv2-ViT-Small features, reduced them to 128 dimensions using PCA while preserving 97.57% variance, standardized them with z-score normalization, and trained SVM, Random Forest, XGBoost, and LightGBM using grid search for hyperparameter tuning. In the third track, we used VGG16 and ResNet50 with ImageNet pretrained weights, froze their convolution layers, replaced final classifiers for binary output, and trained with Adam optimizer at learning rate 0.001 with batch size 16. Alongside these transfer learning models, a Custom CNN with four convolution blocks (3→32→64→128→256) and dropout 0.5 was trained from scratch to serve as a reference baseline.

The YOLO hyperparameters were kept mostly the same across all three variants so that the comparison remained fair. For YOLOv8n, YOLOv11n, and YOLOv11s, the input image size was fixed at 416 by 416 and training was allowed for up to 50 epochs. The learning rate was set to 0.01, momentum to 0.937, and weight decay to 0.0005 for all models. Early stopping patience was fixed at 10 epochs for each model so training could stop if improvement was no longer happening. The only major difference was batch size: YOLOv8n and YOLOv11n used batch size 8, while YOLOv11s used batch size 4 because it is a larger model and requires more memory.

*[Figure 15: Correlation Matrix of PCA Components (Car Plate)]*

---

## 5.2 Mobile Phone Defect Classification

### 5.2.1 Dataset Used

The dataset used is the Mobile Phone Defect Segmentation Dataset from Kaggle. It contains 1,220 images of mobile phone screen surfaces organised into four classes: good (20 images), oil (400 images), scratch (400 images), and stain (400 images). All images have a resolution of 1920 by 1080 pixels in JPEG format. There is a severe class imbalance, as the good class has only 20 samples compared to 400 for each defect class — a ratio of 1:20. This imbalance is realistic, reflecting production environments where defect-free training samples are often limited.

*[Figure 11: Class Distribution for Mobile Phone Defect Dataset]*

*[Figure 13: Sample Defect Images — Good, Oil, Scratch, Stain]*

### 5.2.2 Data Preprocessing

All images were resized to 224 by 224 pixels to match the input size expected by pretrained backbones. Pixel values were normalised using ImageNet statistics (mean: [0.485, 0.456, 0.406], standard deviation: [0.229, 0.224, 0.225]). For the training set, data augmentation included random horizontal flips (probability 0.5), random vertical flips (probability 0.3), random rotation up to 15 degrees, colour jitter with brightness and contrast variations of 0.2, and random affine translations of up to 10%. Validation and test images received only resizing and normalisation — no augmentation — to ensure clean evaluation.

To fix the class imbalance, SMOTE was applied in the feature space, increasing the good class from 14 training samples to approximately 280 samples. A WeightedRandomSampler was also used during training so that each mini-batch contained roughly equal numbers from all four classes.

### 5.2.3 Data Splitting

The data was split using stratified sampling: 70% (854 images) for training, 15% (183 images) for validation, and 15% (183 images) for testing. The stratified split was done using scikit-learn with a fixed random seed of 42. The training set contained 14 good, 280 oil, 280 scratch, and 280 stain images. The validation and test sets each contained 3 good, 60 oil, 60 scratch, and 60 stain images.

### 5.2.4 Model Workflow

In this workflow, all eight pretrained backbones were first loaded with ImageNet weights and kept frozen so their learned visual knowledge could be reused directly. Images from train, validation, and test sets were passed through each backbone to extract feature vectors, and these vectors were saved using FAISS IndexFlatIP and NumPy arrays as persistent cache files. This design avoided repeated feature extraction and made training experiments fast and repeatable. The extracted feature sizes were 4096 for VGG16, 2048 for ResNet50, 1280 for MobileNetV2 and EfficientNet-B0, 384 for DeiT-Small and DINOv2-Small, and 768 for Swin Transformer Tiny and ConvNeXt-Tiny.

After caching, each backbone was paired with a two-layer MLP classifier containing linear layers, batch normalization, ReLU, and dropout. The training setup was kept simple and consistent: Adam was used as optimizer, cosine annealing was used for learning rate control, the maximum training length was 50 epochs, and early stopping patience was set to 7 epochs so overtraining could be avoided. For the hybrid CNN ensemble, features from ResNet50, VGG16, and MobileNetV2 were merged into 7424 dimensions and then reduced to 512 dimensions with PCA while preserving 97.6% variance. For the DINOv2+XGBoost hybrid, DINOv2 features were first standardized, then reduced from 384 to 256 dimensions using PCA, and finally trained with XGBoost using GridSearchCV and stratified 3-fold validation. The XGBoost tuning search included n_estimators values of 100, 300, and 500, max_depth values of 4, 6, and 8, learning_rate values of 0.01, 0.05, and 0.1, and subsample values of 0.8 and 1.0.

*[Figure 16: Pixel-Level Inter-Class Correlation Matrix (Mobile Defect)]*

---

\newpage

# Chapter 6
# Results and Discussion

## 6.1 Results of Car License Plate Detection

The comprehensive evaluation of ten different models revealed strong performance across all three modelling approaches. The results are summarised below.

### YOLO Object Detection Results

Among the YOLO models, YOLOv11n emerged as the top performer with a remarkable mAP50 of 0.996, meaning it correctly detected 99.6% of license plates with proper bounding box placement. YOLOv11s came very close at 0.994, and YOLOv8n achieved 0.966. The improvement from YOLOv8n to YOLOv11n shows how much the newer architecture has improved.

YOLOv11n achieved precision of 0.92 (92% of its predicted plate regions were genuine plates) and recall of 0.89 (it successfully found 89% of all license plates in the test set). The few missed detections involved very small plates, severely occluded plates, or plates at extreme angles.

The minimal difference between YOLOv11n (0.996) and YOLOv11s (0.994) is significant. Despite YOLOv11s having 3.5 times more parameters and taking 3.6 times longer to train, it did not meaningfully outperform the smaller model. This tells us that for license plate detection, the nano variant provides the best balance between accuracy and efficiency.

*[Figure 17: YOLO Model Comparison Chart (mAP50)]*

### Traditional ML Classification Results

For the classification task using DINOv2 features, SVM achieved the highest accuracy of 0.964, correctly classifying all but 3 out of 87 test samples. XGBoost followed closely at 0.942, Random Forest reached 0.885, and LightGBM scored 0.873.

The strong SVM performance shows that when you have good feature representations from a powerful Vision Transformer, even a classical algorithm can achieve excellent results. The 9.1% gap between SVM and LightGBM highlights that algorithm selection still matters even when using the same features.

Analyzing which features mattered most in XGBoost revealed that the first 15 principal components accounted for 68% of the total feature importance, confirming that PCA successfully kept the most valuable information.

*[Figure 18: Traditional ML Classifier Comparison (Car Plate)]*

### Deep Learning Results

VGG16 with transfer learning achieved 0.936 accuracy, ResNet50 reached 0.925, and the Custom CNN scored 0.852. The big gap between transfer learning models and the Custom CNN (8.4% to 8.4%) shows how important pretrained features are when you have limited training data (only 276 images).

VGG16 performed better than ResNet50 despite being an older architecture. This suggests that for this particular task, VGG16's larger feature dimension (4096 vs 2048) provided more discriminative information. However, ResNet50 trained faster (26 minutes vs 74 minutes) due to having fewer parameters in the modified network.

*[Figure 19: Deep Learning Model Comparison (Car Plate)]*

### Complete Performance Summary

**Table 1: Comprehensive Model Performance Summary (Car Plate Detection)**

| Model Category | Model | Primary Metric | Metric Type | Training Time |
|---------------|-------|---------------|-------------|---------------|
| YOLO | YOLOv8n | 0.966 | mAP50 | ~45 min |
| YOLO | YOLOv11n | 0.996 | mAP50 | ~63 min |
| YOLO | YOLOv11s | 0.994 | mAP50 | ~228 min |
| Traditional ML | SVM + ViT Features | 0.964 | Accuracy | ~4 sec |
| Traditional ML | Random Forest + ViT Features | 0.885 | Accuracy | ~15 sec |
| Traditional ML | XGBoost + ViT Features | 0.942 | Accuracy | ~53 sec |
| Traditional ML | LightGBM + ViT Features | 0.873 | Accuracy | ~9 sec |
| Deep Learning | Custom CNN | 0.852 | Accuracy | ~20 min |
| Deep Learning | VGG16 | 0.936 | Accuracy | ~74 min |
| Deep Learning | ResNet50 | 0.925 | Accuracy | ~26 min |

**Table 2: Detailed Performance Metrics by Category (Car Plate Detection)**

| Category | Average Performance | Best Model | Worst Model | Range |
|----------|-------------------|------------|-------------|-------|
| YOLO (mAP50) | 0.985 | YOLOv11n (0.996) | YOLOv8n (0.966) | 0.030 |
| Traditional ML (Accuracy) | 0.916 | SVM (0.964) | LightGBM (0.873) | 0.091 |
| Deep Learning (Accuracy) | 0.904 | VGG16 (0.936) | Custom CNN (0.852) | 0.084 |

---

## 6.2 Results of Mobile Phone Defect Classification

All ten models exceeded 96% accuracy, which is notable since this was done using only frozen pretrained features and lightweight MLP classifier heads without any backbone fine-tuning. The performance gap across all models was only 2.73 percentage points, showing that all tested architectures extract features that are highly suitable for defect classification.

### Best Model: DeiT-Small

DeiT-Small was the clear winner across every evaluation metric. Out of 183 test images, it made only one mistake, where a scratch sample was predicted as oil. This gave near-perfect results with 99.45% accuracy, a macro F1-score of 0.9958, and a macro AUC of 0.9998.

Its confusion matrix shows 100% accuracy on the good, oil, and stain classes, with 98.3% on the scratch class. The per-class precision ranged from 0.983 to 1.000, and per-class recall ranged from 0.983 to 1.000. This outstanding performance comes from the self-attention mechanism of the DeiT transformer, which can look at the entire image at once and capture global texture and pattern differences that local convolutional filters might miss.

*[Figure 21: DeiT-Small Confusion Matrix]*

### Architecture Category Comparison

When grouped by architecture family, the vision transformer group (DeiT-Small and Swin-Tiny) achieved the best average accuracy of 99.18%. The modern CNN category represented by ConvNeXt-Tiny achieved 97.81%, while traditional CNN models including VGG16, ResNet50, MobileNetV2, and EfficientNet-B0 reached an average of 97.68%. Hybrid approaches, including CNN Ensemble and DINOv2+XGBoost, produced an average of 97.27%.

Notably, the hybrid CNN ensemble that combined features from three backbones did not outperform the best individual CNN (ResNet50) or any of the transformers. This suggests that for this task, the quality of individual features matters more than combining multiple feature sources.

### Complete Model Comparison

**Table 3: Comprehensive Model Comparison (Mobile Phone Defect Classification)**

| Rank | Model | Accuracy | F1 Macro | F1 Weighted | Precision Macro | Recall Macro | AUC Macro | Train Time |
|------|-------|----------|----------|-------------|----------------|-------------|-----------|------------|
| 1 | DeiT-Small | 99.45% | 0.9958 | 0.9945 | 0.9959 | 0.9958 | 0.9998 | 1.7s |
| 2 | ResNet50 | 98.91% | 0.9438 | 0.9886 | 0.9919 | 0.9125 | 0.9967 | 3.5s |
| 3 | Swin-Tiny | 98.91% | 0.9438 | 0.9886 | 0.9919 | 0.9125 | 0.9991 | 1.7s |
| 4 | EfficientNet-B0 | 97.81% | 0.9247 | 0.9792 | 0.8918 | 0.9833 | 0.9994 | 1.7s |
| 5 | ConvNeXt-Tiny | 97.81% | 0.8823 | 0.9792 | 0.8669 | 0.9042 | 0.9981 | 1.2s |
| 6 | MobileNetV2 | 97.27% | 0.8783 | 0.9738 | 0.8626 | 0.9000 | 0.9931 | 2.3s |
| 7 | DINOv2+XGBoost | 97.27% | 0.7358 | 0.9649 | 0.7308 | 0.7417 | 0.9820 | 2962.7s |
| 8 | HybridCNN-Ensemble | 97.27% | 0.8506 | 0.9771 | 0.8292 | 0.9000 | 0.9989 | 1.6s |
| 9 | VGG16 | 96.72% | 0.8583 | 0.9698 | 0.8381 | 0.8958 | 0.9940 | 3.5s |
| 10 | DINOv2-Small | 96.72% | 0.8373 | 0.9735 | 0.8172 | 0.8958 | 0.9852 | 0.8s |

*[Figure 20: Comprehensive Model Comparison Bar Chart (Mobile Defect)]*

*[Figure 22: Performance Heatmap — All Models vs All Metrics (Mobile Defect)]*

*[Figure 23: Radar Chart — Top 5 Models (Mobile Defect)]*

### Correlation Analysis

Two types of correlation analysis were done to understand class relationships in more depth. At pixel level, oil and scratch classes showed the highest similarity with correlation value r = 0.896, while the good class was most different from scratch with r = 0.489. This is expected because oil marks and scratches can look visually similar when seen only as raw pixel patterns. At feature level, using DeiT-Small embeddings, class correlations were more evenly distributed between 0.778 and 0.880, which indicates that transformer features capture higher-level and more discriminative patterns than direct pixels. We also checked metric-to-metric correlation and observed that Macro F1 had the strongest relation with precision (r = 0.955), while recall had weaker relation with overall accuracy (r = 0.475).

### FAISS k-NN Baseline

A FAISS k-nearest-neighbour classifier using DeiT-Small features achieved 98.36% accuracy with k=1, remarkably close to the trained MLP's 99.45%. This confirms that the DeiT-Small features are inherently well-separated and that even a simple approach works well when the feature space is good enough.

---

## 6.3 Discussion

Looking at both projects together, several important observations come out.

Transfer learning worked very strongly on small and medium datasets in both studies. In the car plate project, VGG16 with only 8,194 trainable parameters reached 93.6% accuracy, while the Custom CNN with 25.4 million parameters reached 85.2%, which clearly shows the value of pretrained knowledge. In the mobile defect project, all models using frozen pretrained features crossed 96% accuracy on only 1,220 images despite heavy class imbalance. This confirms that features learned from large datasets like ImageNet transfer effectively to practical specialized tasks.

Vision transformers also proved highly competitive, and in some cases clearly better than CNNs. In mobile defect classification, DeiT-Small outperformed all CNN-based models. In car plate classification, DINOv2 transformer features enabled SVM to achieve 96.4% accuracy. YOLO models remained the strongest for full object detection, where YOLOv11n reached mAP50 of 0.996 and offered the best accuracy-efficiency balance among YOLO variants. At the same time, hybrid combinations did not always provide extra value, because CNN Ensemble and DINOv2+XGBoost did not beat the strongest single-model baselines.

Another important practical finding is training speed. Traditional ML models trained in seconds, cached-feature MLP heads trained in one to three seconds, but YOLO training required much longer time from about 45 to 228 minutes. This means model choice should depend not only on final accuracy but also on training budget, deployment constraints, and expected update frequency in real systems.

**Practical deployment recommendations from both studies:**

| Deployment Scenario | Car Plate Project Recommendation | Mobile Defect Project Recommendation |
|--------------------|---------------------------------|------------------------------------|
| Maximum accuracy | YOLOv11n (0.996 mAP50) | DeiT-Small (99.45% accuracy) |
| Real-time edge devices | YOLOv8n | MobileNetV2 or ConvNeXt-Tiny |
| Fast training/prototyping | SVM + DINOv2 features (~4 sec) | DINOv2-Small MLP (~0.8 sec) |
| Interpretable decisions | SVM + DINOv2 features | DINOv2+XGBoost |

*[Figure 24: Accuracy vs Training Time Comparison (Both Projects)]*

*[Figure 25: Overall Performance Summary Across Both Projects]*

**Table 6: Combined Performance Overview Across Both Studies**

| Project | Total Models Tested | Best Model | Best Metric | Dataset Size |
|---------|--------------------|-----------|-----------| ------------|
| Car Plate Detection | 10 | YOLOv11n | 0.996 mAP50 | 433 images |
| Mobile Defect Classification | 10 | DeiT-Small | 99.45% Accuracy | 1,220 images |

---

\newpage

# Chapter 7
# Conclusion and Future Work

## 7.1 Conclusion

This project evaluated a total of twenty machine learning and deep learning models across two real-world computer vision problems — car license plate detection and mobile phone surface defect classification.

For the license plate detection task, ten models spanning three different approaches were tested on a dataset of 433 annotated vehicle images. YOLOv11n achieved the best object detection performance with an mAP50 of 0.996, detecting 99.6% of license plates with accurate bounding box localisation. The minimal improvement from YOLOv11n to the larger YOLOv11s (0.002 difference) shows that lightweight models can match larger ones for focused detection tasks. For classification, SVM with DINOv2 Vision Transformer features achieved the highest accuracy of 0.964, showing that classical machine learning combined with modern feature extractors remains a strong approach. Transfer learning with VGG16 (0.936 accuracy) and ResNet50 (0.925 accuracy) showed the clear benefit of pretrained features over training from scratch, as the Custom CNN only reached 0.852 accuracy.

For the mobile phone defect classification task, ten deep learning models were tested on a dataset of 1,220 screen images with four classes (good, oil, scratch, stain). DeiT-Small, a vision transformer, achieved the best performance across all metrics with 99.45% accuracy, 0.9958 macro F1-score, and 0.9998 macro AUC, misclassifying only one out of 183 test images. All ten models exceeded 96% accuracy, showing that transfer learning with modern pretrained architectures works very well for industrial defect detection even on small datasets and CPU hardware. The hybrid ensemble and XGBoost approaches did not improve over the best individual models, suggesting that architecture quality matters more than combining multiple feature sources.

Across both projects, a clear message appears: YOLO-based models are best when exact object localization is required, vision transformers such as DeiT-Small and DINOv2 are highly effective for feature learning and classification, and transfer learning should be preferred whenever pretrained models are available. The experiments also showed that FAISS-based feature caching makes large comparisons practical even on CPU hardware, and class imbalance can be handled well using SMOTE with weighted sampling. Finally, these results showed that bigger or more complex setups are not always better, because lightweight or single-backbone models often matched or outperformed larger hybrid alternatives.

---

## 7.2 Future Work

There are several useful directions for future extension of this work. A natural next step is fine-tuning selected backbone layers with a small learning rate, especially in the mobile defect pipeline where all backbones were frozen, because this may further improve final accuracy. Model ensembling of top performers can also be tested for stronger robustness, such as combining YOLOv11n with other YOLO variants for plate detection or combining DeiT-Small with ResNet50 for defect classification. More advanced augmentation methods like AutoAugment, CutMix, and MixUp can be explored to improve generalization, particularly for smaller datasets like the car plate set.

Another important direction is model compression through pruning, quantization, or knowledge distillation so that high-performing models can run on mobile and edge devices with low latency. For car plate applications, extending detection to complete end-to-end OCR reading would make the system directly usable in real deployments. For mobile defect applications, moving from classification to pixel-level segmentation would provide exact defect localization. Finally, collecting larger and more diverse datasets, adding explainability tools such as Grad-CAM or attention visualization, and testing complete pipelines in real traffic and factory environments will make the systems more robust, trusted, and deployment-ready.

---

\newpage

# Chapter 8
# Bibliography

[1] Redmon, J., et al. (2016). "You Only Look Once: Unified, Real-Time Object Detection." CVPR.

[2] Ren, S., et al. (2015). "Faster R-CNN: Towards Real-Time Object Detection with Region Proposal Networks." NIPS.

[3] Simonyan, K., & Zisserman, A. (2015). "Very Deep Convolutional Networks for Large-Scale Image Recognition." ICLR.

[4] He, K., et al. (2016). "Deep Residual Learning for Image Recognition." CVPR.

[5] Oquab, M., et al. (2023). "DINOv2: Learning Robust Visual Features without Supervision." arXiv.

[6] Cortes, C., & Vapnik, V. (1995). "Support-Vector Networks." Machine Learning.

[7] Breiman, L. (2001). "Random Forests." Machine Learning.

[8] Chen, T., & Guestrin, C. (2016). "XGBoost: A Scalable Tree Boosting System." KDD.

[9] Ke, G., et al. (2017). "LightGBM: A Highly Efficient Gradient Boosting Decision Tree." NIPS.

[10] Deng, J., et al. (2009). "ImageNet: A Large-Scale Hierarchical Image Database." CVPR.

[11] Lin, T-Y., et al. (2014). "Microsoft COCO: Common Objects in Context." ECCV.

[12] Touvron, H., et al. (2021). "Training Data-efficient Image Transformers & Distillation through Attention." ICML.

[13] Liu, Z., et al. (2021). "Swin Transformer: Hierarchical Vision Transformer using Shifted Windows." ICCV.

[14] Sandler, M., et al. (2018). "MobileNetV2: Inverted Residuals and Linear Bottlenecks." CVPR.

[15] Tan, M. & Le, Q. (2019). "EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks." ICML.

[16] Liu, Z., et al. (2022). "A ConvNet for the 2020s." CVPR.

[17] Chawla, N.V., et al. (2002). "SMOTE: Synthetic Minority Over-sampling Technique." Journal of Artificial Intelligence Research, vol. 16.

[18] Johnson, J., et al. (2021). "Billion-scale Similarity Search with GPUs." IEEE Transactions on Big Data.

[19] Jocher, G., et al. (2023). "Ultralytics YOLOv8." GitHub repository.

[20] Kumar, G. (2023). "Mobile Phone Defect Segmentation Dataset." Kaggle.

[21] Silva, S.M. & Jung, C.R. (2018). "License Plate Detection and Recognition in Unconstrained Scenarios." ECCV.

[22] Laroca, R., et al. (2019). "A Robust Real-Time Automatic License Plate Recognition Based on the YOLO Detector." IJCNN.

[23] Dosovitskiy, A., et al. (2021). "An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale." ICLR.

[24] Everingham, M., et al. (2010). "The Pascal Visual Object Classes Challenge." IJCV.

---

\newpage

# Chapter 9
# Individual Contribution

**Aadi Pathak — 22053420**

Aadi Pathak designed and implemented the full pipeline for the Car License Plate Detection project, including dataset preparation, YOLO model training, DINOv2-based traditional classifier training, and transfer learning experiments with deep learning models. He carried out hyperparameter tuning through grid search across all ten evaluated models, developed the feature extraction and PCA reduction pipeline for the ML classifiers, generated key visual analysis charts such as performance comparison graphs and bounding box distributions, and contributed the methodology, results, and analysis writing for the license plate section of this report. He also participated in combining both projects into one unified final document.

**Anushka Panda — 22053**

Anushka Panda designed and implemented the complete Mobile Phone Defect Classification pipeline, including FAISS-based feature caching, SMOTE-based imbalance handling, and MLP classifier training across all ten models. She implemented feature extraction for all eight backbone networks, developed the hybrid configurations using CNN feature fusion with PCA and DINOv2+XGBoost with GridSearchCV, and prepared major visual outputs including confusion matrices, ROC curves, heatmaps, radar charts, and inter-model agreement analysis. She also contributed the methodology, results, and technical analysis writing for the mobile defect study and co-authored the discussion and conclusion parts of this integrated report.

---
