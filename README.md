# gait-act-classify-imu-data
Activity Classification using the IMU sensor data of Lower limbs 

Lower-Limb Activity Classification using Joint Angles

Project Overview

This project aims to develop an activity classification pipeline for lower-limb movements using joint-angle-based features. The long-term goal is to apply the pipeline to IMU-based gait data collected using Xsens sensors.

Objectives

- To study gait and lower-limb activity patterns
- To develop a joint-angle-based activity classification pipeline
- To validate the pipeline on open-source datasets
- To later apply the pipeline to IMU-based data

Datasets Used

1. Motion Capture Dataset

- Provides Euler joint angles (Z–X–Y order)
- Used for pipeline development and validation

2. NGIMU / Xsens Dataset

- Provides IMU orientation data (quaternions)
- Joint angles estimated using MoJoXlab
- Used for applying the validated pipeline to IMU data

Pipeline Overview

The proposed pipeline consists of the following steps:

Joint angle time series
→ Sliding window segmentation
→ Feature extraction
→ Feature selection
→ Activity classification

Joint Selection

Lower-limb joints only:

Hip
Knee
Ankle

Implementation Status:

- [X] Dataset exploration and selection
- [X] Literature review
- [ ] Sliding window implementation
- [ ] Feature extraction
- [ ] Classifier training and evaluation

Timeline

- January 2026: Literature review and dataset selection

- February 2026: Pipeline implementation

- March–April 2026: Validation and refinement

- May 2026: Final analysis and report submission
