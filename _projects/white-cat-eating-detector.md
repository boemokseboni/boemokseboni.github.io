---
title: 'White Cat Eating Image Detection: A Comparison of Machine Learning Approaches for Camera Images'
description: Can a model tell from one camera frame when the white cat is eating, and does it still work in a scene it has never seen?
order: 3
type: academic
status: complete
meta: Python · Dec 2026
tools:
- Python
topics:
- Machine Learning
image: /assets/images/white_cat_auc_gap.png
image_alt: 'Dot chart of eight image classifiers: every model separates eating from not eating better on familiar scenes (ROC-AUC 0.75–0.90) than on unseen scenes (0.56–0.77), with transfer learning highest in both.'
summary: Can a model tell from one camera frame when the white cat is eating, and does it still work in a scene it has never seen?
old_id: white-cat-detector
---

<p>A household has a white cat, a black cat and a camera on their food bowl. Can a model tell from a single frame when the white cat is eating, without being fooled by the white cat sitting beside the bowl, the black cat eating from it, or an empty scene? And does it still work in a scene it has never seen?</p>

<ul>
  <li>Assembled and audited an 871-image dataset from five public sources, with labeling rules, duplicate removal and session grouping</li>
  <li>Compared k-nearest neighbors, SVM, neural network and random forest models on raw pixels and color histograms against transfer learning with MobileNetV2, and tested automatic cropping to the cat with a YOLOv8 detector</li>
  <li>Evaluated every model with nested cross-validation, once with random folds and once with related images kept together, to measure how well each generalizes</li>
  <li>Transfer learning performed best (F1 = 0.87, ROC-AUC = 0.90) and caught 98% of the main cat's meals, but on unseen scenes no model beat a simple baseline on F1, showing that the system needs training images from the camera it will run on</li>
</ul>

<ul class="tags">
  <li tabindex="0" data-tip="General-purpose programming language widely used for data analysis, automation and machine learning. In this project, it ran every step, from sorting images to training and evaluating the models.">Python</li>
  <li tabindex="0" data-tip="Python library for machine learning: building, training and testing predictive models. In this project, it trained the k-nearest neighbors, SVM, neural network and random forest models and ran the cross-validation.">scikit-learn</li>
  <li tabindex="0" data-tip="Python libraries for building and training neural networks (deep learning). In this project, a pretrained MobileNetV2 network turned each image into 1,280 features for transfer learning.">TensorFlow/Keras</li>
  <li tabindex="0" data-tip="Reusing a model already trained on millions of general images as a starting point for a new task. In this project, it was the most accurate approach under both validation procedures.">Transfer Learning</li>
  <li tabindex="0" data-tip="Teaching a model to sort images into categories. In this project, each camera frame was classified as the white cat eating or not.">Image Classification</li>
  <li tabindex="0" data-tip="A pretrained object detector that finds and boxes objects in an image. In this project, it cropped each image to the cat and its bowl.">YOLOv8</li>
  <li tabindex="0" data-tip="Testing a model on several different splits of the data so the result does not depend on one lucky split. In this project, a nested four-fold design tuned and tested every model, with related images kept together to test generalization.">Cross-Validation</li>
</ul>

<div class="proj-links">
  <a class="project-link" href="{{ '/white-cat-eating-detector/White_Cat_Eating_Detector_Report_Seboni.pdf' | relative_url }}" target="_blank" rel="noopener">📄 Report (PDF)</a>
  <a class="project-link" href="https://github.com/boemokseboni/white-cat-eating-detector" target="_blank" rel="noopener">💻 Code &amp; Results (GitHub)</a>
</div>

<p class="proj-note">Code and report developed with AI assistance.</p>
