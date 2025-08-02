We implemented a peritumoral imaging strategy leveraging 2.5D deep learning models to classify lesions using both DWI and T2WI sequences. This dual-modality framework captured comprehensive spatial heterogeneity by incorporating features from both intratumoral and peritumoral subregions. To enhance the characterization of the tumor microenvironment, the peritumoral region was systematically delineated at incremental radial distances, enabling a detailed comparative analysis of spatial features adjacent to the tumor border. The 2.5D deep learning architecture incorporated the largest tumor cross-section along with surrounding slices, thereby integrating multi-slice contextual information and improving generalization across diverse tumor morphologies. By fusing insights from both radiomics and deep learning approaches, our model achieved superior classification performance, as demonstrated in the workflow illustrated in Figure 1.

![image-20250324102436308](doc\Pipeline.png)

**Figure 1.** Overall workflow of this study.

## Methods

### Data Allocation and Validation

The dataset was randomly divided in a 7:3 ratio, with 70% allocated to the training set and 30% to the independent testing set. An additional external validation cohort was introduced to assess the generalization performance of the developed models.

**Data Preprocessing**: In our study, we enhance the clarity of ultrasound images using a super-resolution reconstruction technique facilitated by a generative adversarial network (GAN) on the OnekeyAI Platform. The preprocessing phase involves cleaning millions of ultrasound images to eliminate noise and standardize intensity values. These images are then downsampled to create low-resolution counterparts, which, alongside the original high-resolution images, are used to train the GAN. The GAN architecture includes a generator that elevates image resolution and a discriminator that assesses these enhancements. This adversarial training meticulously refines the transition from low to high resolution. 



Fig2. Super Resolution Reconstruction: The image exhibits enhanced clarity and increased detail.

### Image Acquisition and Processing

**Image Segmentation**: Manual segmentation of the tumor region was performed using ITK-SNAP by two experienced radiologists. Any discrepancies were resolved by a third senior radiologist with over 20 years of experience to ensure consistency and accuracy.

**Image Standardization**: All images were resampled to a uniform voxel spacing of $1\text{mm} \times 1\text{mm} \times 1\text{mm}$ using a fixed-resolution resampling protocol, ensuring consistency across modalities and improving downstream model robustness.

### Radiomics Signature

#### Peritumoral Region Dilation

To evaluate the diagnostic relevance of the tumor-adjacent microenvironment, the ROI was radially expanded using the mask padding tool from the OnekeyAI platform. Dilation was applied at fixed 2 mm intervals, producing a series of concentric peritumoral regions. These layers were independently analyzed to quantify their contribution to model performance. Figure 2 illustrates the progressive expansion of peritumoral masks.

![image-20250324102436308](doc\Peri.png)

Fig2. Peritumoral from 1mm to 5mm

#### Feature Extraction

Radiomic features were extracted from both intratumoral and peritumoral subregions, encompassing geometric (e.g., shape and size), first-order intensity, and higher-order texture descriptors derived from GLCM, GLRLM, GLSZM, and NGTDM matrices. Feature extraction was conducted using the Pyradiomics package (version 3.0.1) in accordance with IBSI guidelines. Each subregion was modeled independently, facilitating targeted feature selection prior to model construction. A pre-fusion approach was then applied to combine subregional features into a unified descriptor set for enhanced prediction performance.

#### Feature Selection

Initial selection was based on univariate statistical tests (p < 0.05). Highly correlated features (Pearson’s r > 0.9) were removed to avoid redundancy. The mRMR algorithm was then used to identify the 32 most informative features, balancing relevance and redundancy. Final dimensionality reduction was achieved using LASSO regression with 10-fold cross-validation to determine the optimal λ, retaining only the most predictive variables.

#### Signature Building

Machine learning models were developed using the selected features to construct distinct signatures for radiomic, and peritumoral classifications. Hyperparameter optimization was performed using a Grid-Search algorithm with 5-fold cross-validation.

**Radiomics Signature**: Support Vector Machines (SVM) were employed for linear modeling, while complex structures were addressed using RandomForest, ExtraTrees, and LightGBM. These models integrated the refined features to create a nuanced risk assessment framework.

**Peri Radiomics Signature (PeriXmm):** 'X' denotes the peritumoral region. We fused intra-tumor and peritumoral features, using the same feature selection and machine learning algorithms as the Intra Radiomics Signature.

### 2.5D Deep Learning Radiomics

#### Data Preparation and Cropping

A 2.5D data representation was generated by cropping the largest tumor cross-section along with adjacent slices in superior-inferior and anterior-posterior directions. The selected slice range included ±1, ±2, and ±4 slices around the central plane, providing rich spatial context.

For dual-sequence input, DWI and T2WI data were used as two independent channels. A third synthetic channel was generated via Mixup fusion: $c_{mixup} = \frac{c_{DWI} + c_{T2WI}}{2}$. All three channels were concatenated to form a three-channel input for each training sample.

#### Slice-Level Model Training

Each 2D slice was treated as an independent input labeled with the patient’s ground truth. Transfer learning was employed using pre-trained ImageNet weights from ResNet101, VGG19, and DenseNet201 architectures, enabling efficient feature extraction from the limited dataset. Details in Supplementary 1A.

#### Multi-Instance Learning

To aggregate predictions across multiple slices, we adopted multi-instance learning (MIL) strategies. Predictive Likelihood Histograms (PLH) and Bag-of-Words (BoW) with TF-IDF weighting were used to integrate slice-level outputs into patient-level predictions. This approach bridged the gap between deep learning outputs and traditional radiomic features.  Details in Supplementary 1B.

#### Signature Construction

**MIL Signature (MIL)**: After aggregation, statistical t-tests, Pearson correlation filtering, and LASSO regularization were applied to construct the final feature set. Machine learning classifiers including SVM, ExtraTrees, and RandomForest were trained. SMOTE was used to address class imbalance. Model robustness was validated through 5-fold cross-validation and grid search-based hyperparameter tuning.  To further validate the performance of the MIL framework, we introduced an ensemble-based comparison method, as detailed in Supplementary Figure 1C.

### Metrics

**Clinical Signature**: Univariable analysis was conducted to identify significant clinical features (p < 0.05), which were then input into multivariate logistic regression for constructing the clinical model.

**Combined Model**: The final integrated model combined clinical predictors, Peritumoral signatures, and MIL features using stepwise multivariate analysis. Features with p < 0.05 in univariable tests were retained.

**Evaluation Metrics**: Model performance was primarily assessed using Receiver Operating Characteristic (ROC) curves to evaluate discriminative capability. Calibration was verified using calibration plots and the Hosmer-Lemeshow goodness-of-fit test. Clinical utility was assessed via Decision Curve Analysis (DCA), which quantified the net benefit across a range of threshold probabilities. For all signature comparisons, the best-performing model on the validation set was selected to ensure fair and consistent evaluation across different modeling strategies.

### Statistical Analysis

Normality of clinical features was assessed via the Shapiro-Wilk test. For continuous variables, Student’s t-test or Mann-Whitney U test was applied depending on distribution. Categorical variables were compared using the Chi-square test. Baseline characteristics are summarized in Table 1. No significant differences (p > 0.05) were observed between training and testing cohorts, confirming balanced partitioning.

All statistical analyses were conducted using Python 3.7.12 on the OnekeyAI platform (version 3.5.12), with statistical modeling performed via Statsmodels (version 0.13.2). Feature extraction used PyRadiomics (v3.0.1), and machine learning models were implemented in Scikit-learn (v1.0.2).

|     feature_name |       train |        val |        test | pvalue |
| ---------------: | ----------: | ---------: | ----------: | ------ |
|              Age | 64.76±10.17 | 65.51±7.96 | 62.32±10.37 | 0.736  |
|     Tumor_length |   4.19±1.41 |  4.31±1.51 |   4.17±1.56 | 0.742  |
|           Gender |             |            |             | 0.627  |
|                0 |   63(36.63) |  24(32.43) |   31(46.97) |        |
|                1 |  109(63.37) |  50(67.57) |   35(53.03) |        |
|         distance |             |            |             | 0.793  |
|                0 |   67(38.95) |  28(37.84) |   32(48.48) |        |
|                1 |   89(51.74) |  37(50.00) |   28(42.42) |        |
|                2 |    16(9.30) |   9(12.16) |     6(9.09) |        |
|        mrT_stage |             |            |             | 0.066  |
|                2 |   43(25.00) |  22(29.73) |   23(34.85) |        |
|                3 |  119(69.19) |  42(56.76) |   31(46.97) |        |
|                4 |    10(5.81) |  10(13.51) |   12(18.18) |        |
|        mrN_stage |             |            |             | 0.725  |
|                0 |   33(19.19) |  13(17.57) |     6(9.09) |        |
|                1 |   56(32.56) |  28(37.84) |   27(40.91) |        |
|                2 |   83(48.26) |  33(44.59) |   33(50.00) |        |
|              MRF |             |            |             | 0.88   |
|                0 |  108(62.79) |  45(60.81) |   50(75.76) |        |
|                1 |   64(37.21) |  29(39.19) |   16(24.24) |        |
|             EMVI |             |            |             | 0.845  |
|                0 |  110(63.95) |  49(66.22) |   41(62.12) |        |
|                1 |   62(36.05) |  25(33.78) |   25(37.88) |        |
| differentitation |             |            |             | 0.512  |
|                0 |   27(15.70) |   9(12.16) |    7(10.61) |        |
|                1 |  131(76.16) |  56(75.68) |   54(81.82) |        |
|                2 |    14(8.14) |   9(12.16) |     5(7.58) |        |
|              CEA |             |            |             | 0.322  |
|                0 |  104(60.47) |  39(52.70) |   44(66.67) |        |
|                1 |   68(39.53) |  35(47.30) |   22(33.33) |        |
|           CA19_9 |             |            |             | 0.433  |
|                0 |  150(87.21) |  61(82.43) |   64(96.97) |        |
|                1 |   22(12.79) |  13(17.57) |     2(3.03) |        |

Table 1 Baseline characteristic of our cohorts.

## Results

### Clinical Features

We conducted a detailed univariate analysis of all clinical features, focusing on calculating the Odds Ratio (OR) and associated p-values for each feature. Notably, features displaying p-values below 0.05 were considered statistically significant. Consequently, these significant features were selected for further multivariate analysis, serving as critical clinical comparison factors in our subsequent evaluations.

|     feature_name | OR_UNI |    95% CI_UNI | p_value_UNI | OR_MULTI |  95% CI_MULTI | p_value_MULTI |
| ---------------: | -----: | ------------: | ----------: | -------: | ------------: | ------------- |
|           Gender |  0.873 | 0.7660-0.9950 |       0.088 |          |               |               |
|             EMVI |  0.973 | 0.8530-1.1110 |       0.733 |          |               |               |
|              Age |  0.998 | 0.9920-1.0040 |       0.624 |          |               |               |
|              MRF |  1.022 | 0.8970-1.1650 |       0.782 |          |               |               |
|              CEA |  1.045 | 0.9190-1.1900 |       0.574 |          |               |               |
|     Tumor_length |  1.085 | 1.0380-1.1330 |       <0.05 |    1.062 | 1.0140-1.1120 | <0.05         |
|         distance |  1.099 | 0.9940-1.2140 |       0.122 |          |               |               |
|        mrT_stage |  1.115 | 0.9880-1.2590 |       0.139 |          |               |               |
|        mrN_stage |  1.149 | 1.0610-1.2460 |       <0.05 |     1.09 | 1.0020-1.1860 | 0.093         |
|           CA19_9 |  1.207 | 1.0000-1.4580 |         0.1 |          |               |               |
| differentitation |  1.213 | 1.0660-1.3800 |       <0.05 |    1.164 | 1.0240-1.3230 | 0.051         |

Table 2. Univariable and Multivariable Analysis of clinical features.

### Radiomics Signature

#### Feature Analysis

In our study, we extracted 1,547 unique handcrafted radiomic features, organized into shape, first-order, and texture categories. We identified 306 first-order features and 14 shape features, along with a diverse set of texture features. The final Radiomics and Peri Signature incorporated features from three subregions, totaling 3094 features. For additional details, please see [Pyradiomics documentation](http://pyradiomics.readthedocs.io/). The distribution of these feature categories is visually depicted in a figure in our study, providing a concise overview of their proportions within the dataset.

![](img/Intra_feature_ratio.svg)

Fig. 3 Number and ratio of handcrafted features

### Results of MIL Signature

#### Slice Level Results

 The classification performance of three deep learning backbones—ResNet101, VGG19, and DenseNet201—was compared across training, validation, and test cohorts. On the validation set, ResNet101 achieved the highest AUC of 0.705 (95% CI: 0.6581–0.7512), with an accuracy of 0.616, sensitivity of 0.539, specificity of 0.766, PPV of 0.819, and NPV of 0.459. On the test set, ResNet101 maintained stable performance with an AUC of 0.708 (95% CI: 0.6605–0.7545), accuracy of 0.682, sensitivity of 0.611, specificity of 0.767, PPV of 0.759, and NPV of 0.622. In contrast, VGG19 and DenseNet201 showed inferior validation AUCs of 0.599 and 0.660, respectively, despite higher training performance.

ResNet101 exhibited the best balance between training and validation performance, with the highest validation AUC among all backbones. Its consistent generalization ability on the test set further supports its robustness. Therefore, ResNet101 was selected as the backbone architecture for the 2.5D deep learning module in our study.

|   ModelName |   Acc |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| ----------: | ----: | ----: | ------------: | ----------: | ----------: | ----: | ----: | -----: |
|   resnet101 | 0.761 | 0.841 | 0.8191-0.8625 |       0.820 |       0.697 | 0.744 | 0.783 |  train |
|   resnet101 | 0.616 | 0.705 | 0.6581-0.7512 |       0.539 |       0.766 | 0.819 | 0.459 |    val |
|   resnet101 | 0.682 | 0.708 | 0.6605-0.7545 |       0.611 |       0.767 | 0.759 | 0.622 |   test |
|       vgg19 | 0.648 | 0.701 | 0.6717-0.7300 |       0.690 |       0.602 | 0.651 | 0.645 |  train |
|       vgg19 | 0.633 | 0.599 | 0.5464-0.6511 |       0.738 |       0.429 | 0.717 | 0.455 |    val |
|       vgg19 | 0.595 | 0.603 | 0.5508-0.6543 |       0.655 |       0.524 | 0.623 | 0.558 |   test |
| densenet201 | 0.820 | 0.907 | 0.8906-0.9226 |       0.791 |       0.850 | 0.850 | 0.792 |  train |
| densenet201 | 0.618 | 0.660 | 0.6109-0.7099 |       0.589 |       0.674 | 0.780 | 0.456 |    val |
| densenet201 | 0.652 | 0.684 | 0.6362-0.7325 |       0.563 |       0.757 | 0.736 | 0.591 |   test |

Table3. Slice level results of different CNN models.

<img src="img/Slice_2.5D_train_roc.svg" style="zoom: 33%;" /><img src="img/Slice_2.5D_val_roc.svg" style="zoom: 33%;" /><img src="img/Slice_2.5D_test_roc.svg" style="zoom: 33%;" />

Fig4. ROC of different models in slice level prediction.

#### Grad-CAM

To explore the recognition abilities of deep learning models across different samples, we utilized the Gradient-weighted Class Activation Mapping (Grad-CAM) technique. This method visualizes the activations in the final convolutional layer related to class predictions Grad-CAM highlights the image areas most influential to the model’s decisions, thereby improving our understanding of model interpretability.

![4.nii_z_mid](doc/MR2202200050.nii_+02.png)

![9.nii_-04](doc/MR2204250008.nii_+02.png)

Figure 5 displays Grad-CAM visualizations for two representative samples, illustrating how the model selectively attends to different regions across input modalities. From left to right, each triplet consists of the DWI image, T2WI image, and the corresponding Mixup image. These visualizations highlight the spatial focus of the model under each modality, providing insights into the underlying attention mechanisms that contribute to the final prediction. This interpretability is essential for validating the model’s clinical applicability and decision-making process.

#### MIL Fusion Results

We compared the performance of four machine learning models—SVM, RandomForest, ExtraTrees, and LightGBM—across training, validation, and test cohorts. On the validation cohort, the ExtraTrees model achieved the highest AUC of 0.863 (95% CI: 0.783–0.943), with an accuracy of 0.770, sensitivity of 0.857, specificity of 0.600, PPV of 0.808, and NPV of 0.682. In comparison, RandomForest and LightGBM models achieved validation AUCs of 0.821 and 0.793, respectively, while SVM reached 0.787. On the test cohort, ExtraTrees continued to demonstrate favorable performance with an AUC of 0.812 and an accuracy of 0.727, outperforming other models in generalization ability.

Among all evaluated models, ExtraTrees exhibited the best predictive performance on the validation set, with the highest AUC and a balanced trade-off between sensitivity and specificity. Its robust performance on the test set further confirmed its generalization capability. As a result, the ExtraTrees classifier was selected for final signature construction and downstream predictive tasks.

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.919 | 0.988 | 0.975 - 1.000 |       0.978 |       0.855 | 0.879 | 0.973 | train  |
|          SVM |    0.770 | 0.787 | 0.672 - 0.901 |       0.918 |       0.480 | 0.776 | 0.750 | val    |
|          SVM |    0.697 | 0.758 | 0.642 - 0.874 |       0.722 |       0.667 | 0.722 | 0.667 | test   |
| RandomForest |    0.959 | 0.986 | 0.973 - 0.999 |       0.989 |       0.928 | 0.936 | 0.987 | train  |
| RandomForest |    0.770 | 0.821 | 0.722 - 0.920 |       0.857 |       0.600 | 0.808 | 0.682 | val    |
| RandomForest |    0.712 | 0.764 | 0.653 - 0.876 |       0.722 |       0.700 | 0.743 | 0.677 | test   |
|   ExtraTrees |    0.959 | 0.987 | 0.976 - 0.998 |       0.989 |       0.928 | 0.936 | 0.987 | train  |
|   ExtraTrees |    0.770 | 0.863 | 0.783 - 0.943 |       0.857 |       0.600 | 0.808 | 0.682 | val    |
|   ExtraTrees |    0.727 | 0.812 | 0.713 - 0.912 |       0.750 |       0.700 | 0.750 | 0.700 | test   |
|     LightGBM |    0.936 | 0.972 | 0.949 - 0.995 |       0.989 |       0.880 | 0.898 | 0.986 | train  |
|     LightGBM |    0.757 | 0.793 | 0.687 - 0.900 |       0.857 |       0.560 | 0.792 | 0.667 | val    |
|     LightGBM |    0.697 | 0.753 | 0.640 - 0.865 |       0.722 |       0.667 | 0.722 | 0.667 | test   |

Table 4: Evaluation Results of Different Models on the 2.5D MIL models

<img src="img/MIL_model_cv.svg" style="zoom: 33%;" /><img src="img/MIL_model_train_roc.svg" style="zoom: 33%;" /><img src="img/MIL_model_val_roc.svg" style="zoom: 33%;" /><img src="img/MIL_model_test_roc.svg" style="zoom: 33%;" />

Figure 6a: Results of the 5-fold cross-validation used for hyperparameter tuning via GridSearch. Figures 6b-d: Comparative ROC curves of different models across various cohorts for the 2.5D MIL Signature..

### Signature Comparation

On the validation set, the MIL-based model achieved an AUC of 0.863 (95% CI: 0.7832–0.9433), outperforming both the Intra (AUC = 0.744) and the best-performing peri-radiomics model, Peri2mm (AUC = 0.798). Compared with the clinical model (AUC = 0.715), all radiomics-based signatures, including Intra and Peri variants, showed improved predictive performance. Among all five peritumoral dilation settings (1–5 mm), the Peri2mm model achieved the best balance between sensitivity (0.776) and specificity (0.760), with an accuracy of 0.770 and PPV of 0.864. After integrating the MIL, Intra, Peri2mm, and clinical features, the Combined model achieved the highest overall performance on the validation cohort, with an AUC of 0.912 (95% CI: 0.8499–0.9737), accuracy of 0.811, sensitivity of 0.755, and specificity of 0.920. Consistent trends were also observed on the test set, where Combined (AUC = 0.868) and MIL (AUC = 0.812) outperformed individual submodels.

The MIL model demonstrated superior discriminative capability compared to both the intra-tumoral and peritumoral (Peri2mm) radiomics models. Furthermore, all radiomics-based models showed clear advantages over the clinical model. Among the various peritumoral settings, Peri2mm consistently yielded optimal performance across validation and test cohorts. The final Combined model, integrating MIL, Intra, Peri2mm, and clinical features, achieved the highest classification accuracy and generalization ability across all cohorts, confirming the complementary value of multi-source information fusion.

| Signature | Accuracy |   AUC |          95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| --------: | -------: | ----: | --------------: | ----------: | ----------: | ----: | ----: | ------ |
|  Clinical |    0.680 | 0.730 | 0.6557 - 0.8043 |       0.944 |       0.398 | 0.627 | 0.868 | train  |
|     Intra |    0.738 | 0.822 | 0.7612 - 0.8831 |       0.663 |       0.819 | 0.797 | 0.694 | train  |
|   Peri1mm |    0.826 | 0.881 | 0.8302 - 0.9321 |       0.854 |       0.795 | 0.817 | 0.835 | train  |
|   Peri2mm |    0.767 | 0.837 | 0.7778 - 0.8954 |       0.742 |       0.795 | 0.795 | 0.742 | train  |
|   Peri3mm |    0.802 | 0.883 | 0.8343 - 0.9310 |       0.798 |       0.807 | 0.816 | 0.788 | train  |
|   Peri4mm |    0.779 | 0.860 | 0.8064 - 0.9143 |       0.674 |       0.892 | 0.870 | 0.718 | train  |
|   Peri5mm |    0.785 | 0.856 | 0.7999 - 0.9114 |       0.798 |       0.771 | 0.789 | 0.780 | train  |
|  Ensemble |    0.936 | 0.989 | 0.9788 - 0.9984 |       0.933 |       0.940 | 0.943 | 0.929 | train  |
|       MIL |    0.860 | 0.987 | 0.9759 - 0.9981 |       0.742 |       0.988 | 0.985 | 0.781 | train  |
|  Combined |    0.953 | 0.993 | 0.9866 - 1.0000 |       0.944 |       0.964 | 0.966 | 0.941 | train  |
|  Clinical |    0.757 | 0.715 | 0.5860 - 0.8442 |       0.918 |       0.440 | 0.763 | 0.733 | val    |
|     Intra |    0.716 | 0.744 | 0.6209 - 0.8681 |       0.653 |       0.840 | 0.889 | 0.553 | val    |
|   Peri1mm |    0.770 | 0.765 | 0.6460 - 0.8838 |       0.918 |       0.480 | 0.776 | 0.750 | val    |
|   Peri2mm |    0.770 | 0.798 | 0.6821 - 0.9138 |       0.776 |       0.760 | 0.864 | 0.633 | val    |
|   Peri3mm |    0.770 | 0.740 | 0.6054 - 0.8737 |       0.837 |       0.640 | 0.820 | 0.667 | val    |
|   Peri4mm |    0.770 | 0.742 | 0.6162 - 0.8678 |       0.898 |       0.520 | 0.786 | 0.722 | val    |
|   Peri5mm |    0.662 | 0.751 | 0.6371 - 0.8650 |       0.592 |       0.800 | 0.853 | 0.500 | val    |
|  Ensemble |    0.770 | 0.832 | 0.7302 - 0.9335 |       0.755 |       0.800 | 0.881 | 0.625 | val    |
|       MIL |    0.689 | 0.863 | 0.7832 - 0.9433 |       0.531 |       1.000 | 1.000 | 0.521 | val    |
|  Combined |    0.811 | 0.912 | 0.8499 - 0.9737 |       0.755 |       0.920 | 0.949 | 0.657 | val    |
|  Clinical |    0.636 | 0.704 | 0.5760 - 0.8314 |       0.611 |       0.667 | 0.687 | 0.588 | test   |
|     Intra |    0.682 | 0.668 | 0.5316 - 0.8036 |       0.611 |       0.767 | 0.759 | 0.622 | test   |
|   Peri1mm |    0.667 | 0.717 | 0.5906 - 0.8437 |       0.556 |       0.800 | 0.769 | 0.600 | test   |
|   Peri2mm |    0.667 | 0.720 | 0.5972 - 0.8435 |       0.389 |       1.000 | 1.000 | 0.577 | test   |
|   Peri3mm |    0.682 | 0.710 | 0.5852 - 0.8352 |       0.694 |       0.667 | 0.714 | 0.645 | test   |
|   Peri4mm |    0.682 | 0.693 | 0.5632 - 0.8220 |       0.528 |       0.867 | 0.826 | 0.605 | test   |
|   Peri5mm |    0.606 | 0.635 | 0.4996 - 0.7699 |       0.333 |       0.933 | 0.857 | 0.538 | test   |
|  Ensemble |    0.818 | 0.808 | 0.6932 - 0.9235 |       0.694 |       0.967 | 0.962 | 0.725 | test   |
|       MIL |    0.727 | 0.812 | 0.7127 - 0.9123 |       0.750 |       0.700 | 0.750 | 0.700 | test   |
|  Combined |    0.788 | 0.868 | 0.7834 - 0.9518 |       0.722 |       0.867 | 0.867 | 0.722 | test   |

Table 5 prediction performance of Peritumoral Region based rad signatures

<img src="img/train_auc.svg" style="zoom: 33%;" /><img src="img/val_auc.svg" style="zoom: 33%;" /><img src="img/test_auc.svg" style="zoom: 33%;" />

Fig 7. Different signatures‘ AUROC on all cohort.

**Calibration Curve Analysis**: The Hosmer-Lemeshow (HL) test evaluates model calibration by comparing predicted probabilities with actual outcomes, with lower HL values signifying better calibration. Our Nomogram model showed excellent calibration, evidenced by HL values of 0.446 in the training cohort and0.649, 0.986 in val test cohorts, respectively, highlighting its accuracy and reliability in predictions.

<img src="img/train_cali.svg" style="zoom: 33%;" /><img src="img/val_cali.svg" style="zoom: 33%;" /><img src="img/test_cali.svg" style="zoom: 33%;" />

Fig 8 Different signatures' calibration curve on test cohort.

**DeLong Test**: The figure below compares the significance of improvement among different signatures across datasets, revealing that the combined model consistently exhibits notable enhancements over most other individual models. In our experiments, the combined model consistently outperformed traditional radiomics and clinical models with significant improvements, as indicated by p-values less than 0.05.

<img src="img/all_delong_each_cohort_train.svg" style="zoom: 33%;" /><img src="img/all_delong_each_cohort_val.svg" style="zoom: 33%;" /><img src="img/all_delong_each_cohort_test.svg" style="zoom: 33%;" />

Fig 9. Delong et. al. of different signature 

### Clinical Use

**Decision Curve Analysis (DCA)**: Figure 10 displays the DCA curves for both the training and testing cohorts. The analysis of these curves indicates that our Combined model offers a notable advantage in terms of net benefit derived from predicted probabilities.

<img src="img/train_dca.svg" style="zoom: 33%;" /><img src="img/val_dca.svg" style="zoom: 33%;" /><img src="img/test_dca.svg" style="zoom: 33%;" />

Fig 10. Different signatures' decision curve on test cohort.

**Nomogram**: We employed a Nomogram to visualize the results of our Combined model.

![](nomogram.png)

Fig.14 shows the nomogram for clinical use.

## Supplementary

### 1A. Details of Deep Learning training Process

**Data Augmentation**: In this study, we applied Z-score normalization to standardize the intensity distribution across RGB channels in images, which were then used as input for our model. During the training phase, we employed real-time data augmentation techniques, such as random cropping and horizontal and vertical flipping. For the test images, we restricted the preprocessing to normalization only, without applying any augmentation.

**Data Normalization**: We normalized the grayscale values of the image slices using a min-max transformation to adjust the range to [-1, 1]. Each cropped subregion image was resized to 224 × 224 pixels using nearest neighbor interpolation, ensuring compatibility with the input requirements of our deep learning models.

**training Parameters**: To optimize the learning process for our specific image dataset, we adjusted the learning rate using a cosine decay strategy, detailed in the following equation:
$$
\eta_t=\eta_{min}^{i}+\frac{1}{2}(\eta_{max}^{i}-\eta_{min}^{i})(1+\cos(\frac{T_{cur}}{T_i}\pi))
$$
where $\eta_{min}^{i}$ is set to 0, and $\eta_{max}^{i}$ to 0.01, with $T_i$ representing the number of iteration epochs. We utilized SGD (Stochastic Gradient Descent) as the optimizer, and softmax cross entropy as the loss function.

### 1B. Details Multi-Instance Learning-Based Feature Fusion

In our study, we implemented two multi-instance learning fusion techniques. Using 2.5D deep learning models, we created Predict Likelihood Histograms (PLH) that map out the predictive probabilities and labels for each slice, offering a probabilistic summary of the prediction landscape. We also applied a Bag of Words (BoW) approach, segmenting each image into slices and extracting data to compile seven predictive results per sample, using the Term Frequency-Inverse Document Frequency (TF-IDF) method for analysis. Additionally, we enhanced our model by integrating PLH and BoW features with radiomic data, leveraging diverse data sources to improve the representational power and accuracy of our classification tasks.

Our multi-instance learning approach aimed to enhance predictive accuracy by integrating various data points from a single sample into a comprehensive feature set, involving:

1. **Slice Prediction**: Each slice was analyzed using the deep learning model to derive probabilities and labels, denoted as $Slice_{prob}$ and $Slice_{pred}$, retained to two decimal places.

2. **Multi Instance Learning Feature Aggregation**:

   - **Histogram Feature Aggregation**:
     - Distinct numbers were treated as "bins" to count occurrences across types.
     - Frequencies of $Slice_{prob}$ and $Slice_{pred}$ in each bin were tallied and normalized using min-max normalization, resulting in $Histo_{prob}$ and $Histo_{pred}$.

   - **Bag of Words (BoW) Feature Aggregation**:
     - A dictionary was constructed from unique elements in $Slice_{prob}$ and $Slice_{pred}$.
     - Each slice was represented as a vector noting the frequency of each dictionary element, with a TF-IDF transformation applied to emphasize informative features.
     - This resulted in a BoW feature representation for each slice, encapsulating both the presence and significance of features.

3. **Feature Early Fusion**: We integrated $Histo_{prob}$, $Histo_{pred}$, $Bow_{prob}$, and $Bow_{pred}$ using a feature concatenation method ($\oplus$), combining these into a single comprehensive feature vector:
   $$
   feature_{fusion} = Histo_{prob} \oplus Histo_{pred} \oplus Bow_{prob} \oplus Bow_{pred}
   $$

### 1C. Details Different Ensemble Fusion Method

Leveraging the concept of ensemble methods, we combined the predicted probabilities from different cross-sectional images of the same patient to enhance predictive performance and robustness. Specifically, we implemented two distinct approaches to perform this ensemble fusion: using the maximum and the average values of the predictions. 

The first approach involves taking the maximum predicted probability among all slices for a given patient. This method tends to highlight the most abnormal features detected across slices, which might indicate the presence of pathological findings more assertively. The mathematical representation for the maximum ensemble method is as follows:
$$
P_{\text{max}} = \max(P_{+1}, P_{+2},P_{+4}, P_{max\_roi},P_{-1}, P_{-2},P_{-4})P_{\text{max}} = \max(P_{+1}, P_{+2},P_{+4}, P_{max\_roi},P_{-1}, P_{-2},P_{-4})
$$


The second approach averages the predicted probabilities across all slices. This method provides a more balanced view that incorporates contributions from all slices, potentially smoothing out any anomalies that might appear in a single slice. The formula for calculating the average predicted probability is:
$$
P_{\text{mean}} = \frac{1}{n} \sum {(P_{+1}, P_{+2},P_{+4}, P_{max\_roi},P_{-1}, P_{-2},P_{-4})}
$$
where $ P_{\text{max}} $ is the maximum probability , where$ P_{\text{mean}} $ represents the average probability and$P_{+1}, P_{+2},P_{+4}, P_{max\_roi},P_{-1}, P_{-2},P_{-4}$are the predicted probabilities for each slice.

Detailed comparisons between these two ensemble methods are available, offering insights into their respective advantages and limitations in the context of medical image analysis. These comparative analyses help in selecting the most appropriate ensemble strategy based on specific clinical and diagnostic requirements.

#### Results of Ensemble Fusion

| Method |   Acc |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----: | ----: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|   mean | 0.930 | 0.989 | 0.9788-0.9984 |       0.978 |       0.880 | 0.897 | 0.973 | train  |
|   mean | 0.797 | 0.832 | 0.7302-0.9335 |       0.898 |       0.600 | 0.815 | 0.750 | val    |
|   mean | 0.758 | 0.808 | 0.6932-0.9235 |       0.778 |       0.733 | 0.778 | 0.733 | test   |
|    max | 0.587 | 0.938 | 0.9045-0.9706 |       1.000 |       0.145 | 0.556 | 1.000 | train  |
|    max | 0.676 | 0.804 | 0.6989-0.9092 |       1.000 |       0.040 | 0.671 | 1.000 | val    |
|    max | 0.591 | 0.812 | 0.7017-0.9224 |       0.917 |       0.200 | 0.579 | 0.667 | test   |

Table1. Metrics of different method

<img src="img/Ensemble_resnet101_mean_roc.svg" style="zoom: 50%;" /><img src="img/Ensemble_resnet101_max_roc.svg" style="zoom: 50%;" />

Table1. ROC of different method

### 2A. Details of Radiomics Signature

<img src="img/Intra_feature_lasso.svg" alt="coeff" style="zoom: 33%;" /><img src="img/Intra_feature_mse.svg" alt="mse" style="zoom: 33%;" /><img src="img/Intra_feature_weights.svg" alt="feat" style="zoom: 33%;" />

Fig.1. Coefficients of 10 fold cross validation, Fig.1  MSE of 10 fold cross validation, Fig.1 The histogram of the Rad-score based on the selected features. 

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.686 | 0.732 | 0.657 - 0.807 |       0.629 |       0.747 | 0.727 | 0.653 | train  |
|          SVM |    0.622 | 0.640 | 0.511 - 0.769 |       0.592 |       0.680 | 0.784 | 0.459 | val    |
|          SVM |    0.606 | 0.584 | 0.444 - 0.725 |       0.389 |       0.867 | 0.778 | 0.542 | test   |
| RandomForest |    0.738 | 0.822 | 0.761 - 0.883 |       0.663 |       0.819 | 0.797 | 0.694 | train  |
| RandomForest |    0.716 | 0.744 | 0.621 - 0.868 |       0.653 |       0.840 | 0.889 | 0.553 | val    |
| RandomForest |    0.682 | 0.668 | 0.532 - 0.804 |       0.611 |       0.767 | 0.759 | 0.622 | test   |
|   ExtraTrees |    0.826 | 0.893 | 0.847 - 0.938 |       0.798 |       0.855 | 0.855 | 0.798 | train  |
|   ExtraTrees |    0.703 | 0.641 | 0.499 - 0.782 |       0.776 |       0.560 | 0.776 | 0.560 | val    |
|   ExtraTrees |    0.727 | 0.747 | 0.626 - 0.867 |       0.583 |       0.900 | 0.875 | 0.643 | test   |
|     LightGBM |    0.808 | 0.878 | 0.826 - 0.929 |       0.843 |       0.771 | 0.798 | 0.821 | train  |
|     LightGBM |    0.608 | 0.643 | 0.507 - 0.779 |       0.551 |       0.720 | 0.794 | 0.450 | val    |
|     LightGBM |    0.652 | 0.691 | 0.562 - 0.819 |       0.444 |       0.900 | 0.842 | 0.574 | test   |

Table 1. Model Performance of Different Machine Learning Algorithms in each cohorts.

<img src="img/Intra_model_train_roc.svg" style="zoom: 33%;" /><img src="img/Intra_model_val_roc.svg" style="zoom: 33%;" /><img src="img/Intra_model_test_roc.svg" style="zoom: 33%;" />

Figure 2 ROC Curves of Different Models in each cohort. 

### 2B. Details of Peritumoral Signature

#### Peri1mm

<img src="img/Peri1mm_feature_lasso.svg" alt="coeff" style="zoom: 33%;" /><img src="img/Peri1mm_feature_mse.svg" alt="mse" style="zoom: 33%;" /><img src="img/Peri1mm_feature_weights.svg" alt="feat" style="zoom: 33%;" />

Fig.1. Coefficients of 10 fold cross validation, Fig.1  MSE of 10 fold cross validation, Fig.1 The histogram of the Rad-score based on the selected features. 

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.686 | 0.766 | 0.696 - 0.836 |       0.528 |       0.855 | 0.797 | 0.628 | train  |
|          SVM |    0.730 | 0.651 | 0.511 - 0.791 |       0.857 |       0.480 | 0.764 | 0.632 | val    |
|          SVM |    0.621 | 0.610 | 0.471 - 0.749 |       0.472 |       0.800 | 0.739 | 0.558 | test   |
| RandomForest |    0.826 | 0.885 | 0.837 - 0.934 |       0.854 |       0.795 | 0.817 | 0.835 | train  |
| RandomForest |    0.730 | 0.708 | 0.583 - 0.834 |       0.878 |       0.440 | 0.754 | 0.647 | val    |
| RandomForest |    0.652 | 0.700 | 0.574 - 0.826 |       0.722 |       0.567 | 0.667 | 0.630 | test   |
|   ExtraTrees |    0.826 | 0.881 | 0.830 - 0.932 |       0.854 |       0.795 | 0.817 | 0.835 | train  |
|   ExtraTrees |    0.770 | 0.765 | 0.646 - 0.884 |       0.918 |       0.480 | 0.776 | 0.750 | val    |
|   ExtraTrees |    0.667 | 0.717 | 0.591 - 0.844 |       0.556 |       0.800 | 0.769 | 0.600 | test   |
|     LightGBM |    0.901 | 0.972 | 0.953 - 0.990 |       0.876 |       0.928 | 0.929 | 0.875 | train  |
|     LightGBM |    0.716 | 0.718 | 0.586 - 0.850 |       0.755 |       0.640 | 0.804 | 0.571 | val    |
|     LightGBM |    0.561 | 0.625 | 0.489 - 0.760 |       0.250 |       0.933 | 0.818 | 0.509 | test   |

Table 1. Model Performance of Different Machine Learning Algorithms in each cohorts.

<img src="img/Peri1mm_model_train_roc.svg" style="zoom: 33%;" /><img src="img/Peri1mm_model_val_roc.svg" style="zoom: 33%;" /><img src="img/Peri1mm_model_test_roc.svg" style="zoom: 33%;" />

Figure 2 ROC Curves of Different Models in each cohort. 

#### Peri2mm

<img src="img/Peri2mm_feature_lasso.svg" alt="coeff" style="zoom: 33%;" /><img src="img/Peri2mm_feature_mse.svg" alt="mse" style="zoom: 33%;" /><img src="img/Peri2mm_feature_weights.svg" alt="feat" style="zoom: 33%;" />

Fig.1. Coefficients of 10 fold cross validation, Fig.1  MSE of 10 fold cross validation, Fig.1 The histogram of the Rad-score based on the selected features. 

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.674 | 0.711 | 0.634 - 0.788 |       0.472 |       0.892 | 0.824 | 0.612 | train  |
|          SVM |    0.703 | 0.667 | 0.533 - 0.801 |       0.673 |       0.760 | 0.846 | 0.543 | val    |
|          SVM |    0.697 | 0.708 | 0.579 - 0.838 |       0.778 |       0.600 | 0.700 | 0.692 | test   |
| RandomForest |    0.820 | 0.896 | 0.851 - 0.942 |       0.921 |       0.711 | 0.774 | 0.894 | train  |
| RandomForest |    0.730 | 0.727 | 0.598 - 0.856 |       0.755 |       0.680 | 0.822 | 0.586 | val    |
| RandomForest |    0.697 | 0.761 | 0.644 - 0.878 |       0.472 |       0.967 | 0.944 | 0.604 | test   |
|   ExtraTrees |    0.767 | 0.837 | 0.778 - 0.895 |       0.742 |       0.795 | 0.795 | 0.742 | train  |
|   ExtraTrees |    0.770 | 0.798 | 0.682 - 0.914 |       0.776 |       0.760 | 0.864 | 0.633 | val    |
|   ExtraTrees |    0.667 | 0.720 | 0.597 - 0.844 |       0.389 |       1.000 | 1.000 | 0.577 | test   |
|     LightGBM |    0.709 | 0.851 | 0.794 - 0.907 |       0.506 |       0.928 | 0.882 | 0.636 | train  |
|     LightGBM |    0.689 | 0.738 | 0.608 - 0.869 |       0.633 |       0.800 | 0.861 | 0.526 | val    |
|     LightGBM |    0.667 | 0.710 | 0.582 - 0.838 |       0.500 |       0.867 | 0.818 | 0.591 | test   |

Table 1. Model Performance of Different Machine Learning Algorithms in each cohorts.

<img src="img/Peri2mm_model_train_roc.svg" style="zoom: 33%;" /><img src="img/Peri2mm_model_val_roc.svg" style="zoom: 33%;" /><img src="img/Peri2mm_model_test_roc.svg" style="zoom: 33%;" />

Figure 2 ROC Curves of Different Models in each cohort. 

#### Peri3mm

<img src="img/Peri3mm_feature_lasso.svg" alt="coeff" style="zoom: 33%;" /><img src="img/Peri3mm_feature_mse.svg" alt="mse" style="zoom: 33%;" /><img src="img/Peri3mm_feature_weights.svg" alt="feat" style="zoom: 33%;" />

Fig.1. Coefficients of 10 fold cross validation, Fig.1  MSE of 10 fold cross validation, Fig.1 The histogram of the Rad-score based on the selected features. 

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.645 | 0.687 | 0.609 - 0.766 |       0.764 |       0.518 | 0.630 | 0.672 | train  |
|          SVM |    0.635 | 0.599 | 0.457 - 0.741 |       0.653 |       0.600 | 0.762 | 0.469 | val    |
|          SVM |    0.667 | 0.666 | 0.532 - 0.799 |       0.528 |       0.833 | 0.792 | 0.595 | test   |
| RandomForest |    0.802 | 0.883 | 0.834 - 0.931 |       0.798 |       0.807 | 0.816 | 0.788 | train  |
| RandomForest |    0.770 | 0.740 | 0.605 - 0.874 |       0.837 |       0.640 | 0.820 | 0.667 | val    |
| RandomForest |    0.682 | 0.710 | 0.585 - 0.835 |       0.694 |       0.667 | 0.714 | 0.645 | test   |
|   ExtraTrees |    0.692 | 0.768 | 0.699 - 0.837 |       0.618 |       0.771 | 0.743 | 0.653 | train  |
|   ExtraTrees |    0.635 | 0.718 | 0.584 - 0.853 |       0.653 |       0.600 | 0.762 | 0.469 | val    |
|   ExtraTrees |    0.591 | 0.619 | 0.480 - 0.758 |       0.417 |       0.800 | 0.714 | 0.533 | test   |
|     LightGBM |    0.797 | 0.885 | 0.836 - 0.933 |       0.764 |       0.831 | 0.829 | 0.767 | train  |
|     LightGBM |    0.730 | 0.729 | 0.596 - 0.862 |       0.735 |       0.720 | 0.837 | 0.581 | val    |
|     LightGBM |    0.667 | 0.702 | 0.576 - 0.828 |       0.639 |       0.700 | 0.719 | 0.618 | test   |

Table 1. Model Performance of Different Machine Learning Algorithms in each cohorts.

<img src="img/Peri3mm_model_train_roc.svg" style="zoom: 33%;" /><img src="img/Peri3mm_model_val_roc.svg" style="zoom: 33%;" /><img src="img/Peri3mm_model_test_roc.svg" style="zoom: 33%;" />

Figure 2 ROC Curves of Different Models in each cohort. 

#### Peri4mm

<img src="img/Peri4mm_feature_lasso.svg" alt="coeff" style="zoom: 33%;" /><img src="img/Peri4mm_feature_mse.svg" alt="mse" style="zoom: 33%;" /><img src="img/Peri4mm_feature_weights.svg" alt="feat" style="zoom: 33%;" />

Fig.1. Coefficients of 10 fold cross validation, Fig.1  MSE of 10 fold cross validation, Fig.1 The histogram of the Rad-score based on the selected features. 

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.779 | 0.860 | 0.806 - 0.914 |       0.674 |       0.892 | 0.870 | 0.718 | train  |
|          SVM |    0.770 | 0.742 | 0.616 - 0.868 |       0.898 |       0.520 | 0.786 | 0.722 | val    |
|          SVM |    0.682 | 0.693 | 0.563 - 0.822 |       0.528 |       0.867 | 0.826 | 0.605 | test   |
| RandomForest |    0.820 | 0.881 | 0.831 - 0.931 |       0.888 |       0.747 | 0.790 | 0.861 | train  |
| RandomForest |    0.662 | 0.732 | 0.606 - 0.858 |       0.592 |       0.800 | 0.853 | 0.500 | val    |
| RandomForest |    0.742 | 0.744 | 0.621 - 0.868 |       0.722 |       0.767 | 0.788 | 0.697 | test   |
|   ExtraTrees |    0.733 | 0.789 | 0.721 - 0.857 |       0.697 |       0.771 | 0.765 | 0.703 | train  |
|   ExtraTrees |    0.730 | 0.681 | 0.542 - 0.820 |       0.776 |       0.640 | 0.809 | 0.593 | val    |
|   ExtraTrees |    0.621 | 0.656 | 0.524 - 0.788 |       0.528 |       0.733 | 0.704 | 0.564 | test   |
|     LightGBM |    0.802 | 0.888 | 0.841 - 0.935 |       0.719 |       0.892 | 0.877 | 0.747 | train  |
|     LightGBM |    0.703 | 0.635 | 0.492 - 0.778 |       0.776 |       0.560 | 0.776 | 0.560 | val    |
|     LightGBM |    0.773 | 0.780 | 0.665 - 0.894 |       0.750 |       0.800 | 0.818 | 0.727 | test   |

Table 1. Model Performance of Different Machine Learning Algorithms in each cohorts.

<img src="img/Peri4mm_model_train_roc.svg" style="zoom: 33%;" /><img src="img/Peri4mm_model_val_roc.svg" style="zoom: 33%;" /><img src="img/Peri4mm_model_test_roc.svg" style="zoom: 33%;" />

Figure 2 ROC Curves of Different Models in each cohort. 

#### Peri5mm

<img src="img/Peri5mm_feature_lasso.svg" alt="coeff" style="zoom: 33%;" /><img src="img/Peri5mm_feature_mse.svg" alt="mse" style="zoom: 33%;" /><img src="img/Peri5mm_feature_weights.svg" alt="feat" style="zoom: 33%;" />

Fig.1. Coefficients of 10 fold cross validation, Fig.1  MSE of 10 fold cross validation, Fig.1 The histogram of the Rad-score based on the selected features. 

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.657 | 0.709 | 0.634 - 0.784 |       0.461 |       0.867 | 0.788 | 0.600 | train  |
|          SVM |    0.608 | 0.697 | 0.578 - 0.817 |       0.490 |       0.840 | 0.857 | 0.457 | val    |
|          SVM |    0.591 | 0.639 | 0.504 - 0.774 |       0.278 |       0.967 | 0.909 | 0.527 | test   |
| RandomForest |    0.785 | 0.856 | 0.800 - 0.911 |       0.798 |       0.771 | 0.789 | 0.780 | train  |
| RandomForest |    0.662 | 0.751 | 0.637 - 0.865 |       0.592 |       0.800 | 0.853 | 0.500 | val    |
| RandomForest |    0.606 | 0.635 | 0.500 - 0.770 |       0.333 |       0.933 | 0.857 | 0.538 | test   |
|   ExtraTrees |    0.802 | 0.876 | 0.826 - 0.926 |       0.775 |       0.831 | 0.831 | 0.775 | train  |
|   ExtraTrees |    0.703 | 0.720 | 0.598 - 0.842 |       0.735 |       0.640 | 0.800 | 0.552 | val    |
|   ExtraTrees |    0.667 | 0.666 | 0.530 - 0.801 |       0.833 |       0.467 | 0.652 | 0.700 | test   |
|      XGBoost |    0.994 | 1.000 | 1.000 - 1.000 |       0.989 |       1.000 | 1.000 | 0.988 | train  |
|      XGBoost |    0.676 | 0.752 | 0.637 - 0.867 |       0.653 |       0.720 | 0.821 | 0.514 | val    |
|      XGBoost |    0.667 | 0.658 | 0.523 - 0.794 |       0.472 |       0.900 | 0.850 | 0.587 | test   |
|     LightGBM |    0.762 | 0.841 | 0.783 - 0.898 |       0.697 |       0.831 | 0.816 | 0.719 | train  |
|     LightGBM |    0.689 | 0.731 | 0.602 - 0.860 |       0.633 |       0.800 | 0.861 | 0.526 | val    |
|     LightGBM |    0.652 | 0.669 | 0.537 - 0.802 |       0.694 |       0.600 | 0.676 | 0.621 | test   |

Table 1. Model Performance of Different Machine Learning Algorithms in each cohorts.

<img src="img/Peri5mm_model_train_roc.svg" style="zoom: 33%;" /><img src="img/Peri5mm_model_val_roc.svg" style="zoom: 33%;" /><img src="img/Peri5mm_model_test_roc.svg" style="zoom: 33%;" />

Figure 2 ROC Curves of Different Models in each cohort. 

### 2C. Details of Clinical Model

|   model_name | Accuracy |   AUC |        95% CI | Sensitivity | Specificity |   PPV |   NPV | Cohort |
| -----------: | -------: | ----: | ------------: | ----------: | ----------: | ----: | ----: | ------ |
|          SVM |    0.570 | 0.645 | 0.562 - 0.729 |       0.371 |       0.783 | 0.647 | 0.537 | train  |
|          SVM |    0.473 | 0.699 | 0.561 - 0.837 |       0.286 |       0.840 | 0.778 | 0.375 | val    |
|          SVM |    0.545 | 0.667 | 0.536 - 0.797 |       0.194 |       0.967 | 0.875 | 0.500 | test   |
| RandomForest |    0.680 | 0.730 | 0.656 - 0.804 |       0.944 |       0.398 | 0.627 | 0.868 | train  |
| RandomForest |    0.743 | 0.715 | 0.586 - 0.844 |       0.878 |       0.480 | 0.768 | 0.667 | val    |
| RandomForest |    0.576 | 0.704 | 0.576 - 0.831 |       0.917 |       0.167 | 0.569 | 0.625 | test   |
|   ExtraTrees |    0.680 | 0.751 | 0.680 - 0.823 |       0.843 |       0.506 | 0.647 | 0.750 | train  |
|   ExtraTrees |    0.730 | 0.696 | 0.560 - 0.833 |       0.816 |       0.560 | 0.784 | 0.609 | val    |
|   ExtraTrees |    0.591 | 0.661 | 0.528 - 0.794 |       0.583 |       0.600 | 0.636 | 0.545 | test   |
|     LightGBM |    0.640 | 0.705 | 0.628 - 0.782 |       0.685 |       0.590 | 0.642 | 0.636 | train  |
|     LightGBM |    0.473 | 0.694 | 0.553 - 0.836 |       0.306 |       0.800 | 0.750 | 0.370 | val    |
|     LightGBM |    0.591 | 0.625 | 0.490 - 0.761 |       0.750 |       0.400 | 0.600 | 0.571 | test   |

Table 1. Model Performance of Different Machine Learning Algorithms in each cohorts.

<img src="img/Clinical_model_train_roc.svg" style="zoom: 33%;" /><img src="img/Clinical_model_val_roc.svg" style="zoom: 33%;" /><img src="img/Clinical_model_test_roc.svg" style="zoom: 33%;" />

Figure 2 ROC Curves of Different Models in each cohort. 
