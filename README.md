# ReVision — أَثَر

Deep Learning for Material Classification

[Portfolio case study](https://ajwanturki.github.io/projects/garbage-classification.html)

## Project details

- **Field:** Computer Vision · Deep Learning · Sustainability

- **Context:** Computer vision project

- **Tools:** CNN · ResNet18 · Transfer learning · AdamW

- **Contribution:** Computer vision and deep learning application · Model evaluation

## Repository scope

This repository documents the portfolio case study. Original implementation files and datasets are not included.

## Overview

ReVision is a computer vision and deep learning project exploring automated image-based material classification within the context of sorting, recycling, and environmental sustainability.

The project investigates how models can learn visual characteristics and distinguish between different material categories.

## Project motivation

Material recognition and classification are potential applications of computer vision in resource management and sorting-related technologies.

The project focused on developing visual classification models, examining their performance, and comparing approaches to improve discrimination between material categories.

## Dataset

The project used a dataset containing 15,561 images distributed across 12 material categories.

Dataset exploration involved reviewing class distribution and image characteristics to understand potential challenges affecting training and classification.

## Data Preparation

Images were prepared according to model requirements, alongside data augmentation intended to increase the diversity of training examples.

The dataset review identified class imbalance, with the clothes category substantially more represented than other categories. The documented quality check found no corrupted images.

## Methodology

Convolutional neural networks (CNNs) were used to investigate material classification, alongside transfer learning with ResNet18.

The documented CNN-6 configuration used AdamW, a learning rate of 0.0003, weight decay of 1e-4, 15 epochs, data augmentation, and a scheduler.

## Model Evaluation

Model performance was examined with classification metrics and analytical visualizations, including confusion matrices.

The evaluation considered overall performance and category-level errors to understand how effectively the models distinguish between materials.

## Findings

The supplied project content reports a validation accuracy of 93.4% for the project experiments.

This is validation accuracy, not test accuracy, and should not be interpreted as guaranteed performance on unseen images or in real-world environments.

## My contribution

I worked on developing and evaluating image classification models, applying deep-learning methods and data-preparation techniques.

## Visual documentation

Figures are available in the portfolio case study linked above.

- **Dataset class distribution:** Clothes is the most represented category, indicating class imbalance.

- **CNN confusion matrix:** Diagonal counts represent correct predictions; off-diagonal counts show classification errors.

<!-- PROJECT-GALLERY-START -->

## Project Gallery

### Dataset class distribution

![Dataset class distribution](assets/athar-class-distribution.png)

Clothes is the most represented category, indicating class imbalance.

### CNN confusion matrix

![CNN confusion matrix](assets/athar-confusion-matrix.png)

Diagonal counts represent correct predictions; off-diagonal counts show classification errors.

<!-- PROJECT-GALLERY-END -->


<!-- PORTFOLIO-LINK -->
[Read the full case study](https://ajwanturki.github.io/projects/garbage-classification.html)
