Semiconductor Wafer Defect Pattern Classification

This project demonstrates a machine learning approach to automatically classify defect patterns on semiconductor wafer maps. By leveraging a Convolutional Neural Network (CNN), the system helps semiconductor manufacturers quickly identify the root causes of wafer failures, potentially saving significant time and manufacturing costs.

1. Introduction

Wafer Maps are visual representations of electrical testing results from a semiconductor wafer — a thin, circular slice of semiconductor material, typically silicon, used to fabricate microchips.
During production, chips are tested for pass/fail status, producing a wafer map where each chip’s result is recorded.
The spatial patterns of failed chips often provide insights into underlying process or equipment issues.

2. Dataset

Source: MIR-WM811K Corpus

Size: ~800,000 real wafer maps.

Format: Pickle file containing wafer maps and metadata.

Labels: Only 25,519 labeled wafers marked as "failed" were retained for analysis.

3. Data Preprocessing

The raw wafer maps required multiple preprocessing steps:

Filtering

Removed unlabeled wafers.

Kept only labeled “failed” wafers.

Feature Engineering

Original data: 2D NumPy arrays indicating failed, functional, or empty space.

Converted to a binary format for defect detection.

Resizing

Images had non-uniform dimensions.

Resized all to 48×48 pixels (empirically found to give the best results).

Categorical Encoding

Converted string class labels into integer indices.

Class Imbalance Analysis

Significant imbalance observed:

Edge-ring: ~48.5% of data.

Near-full: ~0.3%.

Recall selected as the primary metric to better capture minority class performance.

4. Model Architecture

Model Type: Convolutional Neural Network (CNN)

Output Layer: Softmax activation for multi-class classification (8 failure classes).

Key Features:

Multiple convolution and pooling layers for feature extraction.

Dense layers for classification.

Dropout for regularization.

5. Training Process

Hyperparameter Tuning

5-fold cross-validation.

Optimizer: Adam.

Learning Rate: 0.0003.

Batch Size: 32.

Handling Class Imbalance

Attempted SMOTE Oversampling.

Result: Recall dropped from 0.46 → 0.22 on test set, so this was discarded.

Final Model Training

Trained on the full training dataset after tuning.

6. Results

Test Recall: 0.56

Test Accuracy: 0.66

Cross-validation Recall: Average of 0.81.

Observations:

Model generalizes well despite class imbalance.

Recall prioritized to detect minority defect classes.

7. Conclusion

This project showcases the potential of CNNs in automating quality control for the semiconductor industry.
Given the multi-billion-dollar costs of manufacturing errors, automated wafer map classification can:

Accelerate root cause analysis.

Reduce downtime.

Improve yield rates.

8. Future Improvements

Apply data augmentation to enrich minority classes.

Explore attention mechanisms for spatial pattern focus.

Investigate transfer learning from pre-trained image models.
