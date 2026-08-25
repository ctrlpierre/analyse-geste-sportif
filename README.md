# Pose Estimation and Kinematic Analysis: Application to Tennis

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![MMPose](https://img.shields.io/badge/MMPose-OpenMMLab-red?style=flat)
![Colab](https://img.shields.io/badge/Google_Colab-Compatible-orange?style=flat&logo=google-colab)

This project was carried out as part of our **Double Major in Mathematics and Computer Science**. It aims to analyze the technical movement of the tennis forehand using computer vision techniques (Pose Estimation) and kinematic analysis.

## Authors
* **Bastien BABU**
* **Jérémy CLAUX**
* **Pierre PARODI**
* **David QASSEMYAR**

---

## Project Description

The objective is to extract precise biomechanical data from a simple video of a tennis player, then to model the movement to analyze the speed and predict the future trajectory of the arm.

### Main Features:
1.  **Pose Detection (Human Pose Estimation):** Use of the **HRNet** (High-Resolution Net) model via the MMPose library to identify 17 body keypoints.
2.  **Kinematic Analysis:**
    * Calculation of wrist speeds and accelerations.
    * Visualization of 2D trajectories.
    * Data smoothing by moving average to reduce detection noise.
3.  **Prediction:** Attempt to predict the future trajectory of the movement via a recurrent neural network (**LSTM**).

### Technical Choices:
* **Model:** We favored **HRNet** on CPU for its spatial accuracy and robustness to occlusions, after experimenting with *RTMPose* (whose GPU implementation proved unstable in our environment).
* **Data:** Frame-by-frame processing to guarantee the stability of kinematic calculations.

---

## Installation and Usage

This project was designed to run on **Google Colab** in order to facilitate the management of the complex dependencies of `mmcv` and `mmpose`.

### Run the project:
1.  Open the main notebook: `notebooks/main_analyse_hrnet.ipynb`.
2.  Click on the "Open in Colab" badge (if you are hosting the repository on GitHub).
3.  Execute the cells sequentially. The script handles the installation of the `mmpose`, `mmdet`, and `mmcv-lite` libraries automatically.

### File Structure:
* `notebooks/main_analyse_hrnet.ipynb`: The complete code (installation, inference, graphical analysis, LSTM).
* `notebooks/experiments/`: Contains our attempts to install GPU models (RTMPose).
* `report/`: The complete project report in PDF format with detailed explanations.

---

## Results

We successfully:
* Generated a fluid skeleton of the player in motion.
* Traced the wrist speed curve (the forehand "loop").
* Identified the limitations of 2D analysis (flattening of perspectives distorting certain angles).

> See the [Complete Report](report/Rapport_Estimation_Pose.pdf) for detailed graphs.

---

## Technologies Used
* **Python**
* **OpenMMLab** (MMPose, MMCV, MMDet, HRNet)
* **OpenCV** (Video Processing)
* **Matplotlib** (Data Visualization)
* **TensorFlow / Keras** (LSTM Model)
