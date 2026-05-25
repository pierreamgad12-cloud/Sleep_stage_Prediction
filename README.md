# Sleep Stage Prediction from Wearable Sensor Data

## Overview
This project predicts sleep stages using non-invasive data collected from wearable sensors. By analyzing physiological signals such as heart rate, step count, and acceleration, we demonstrate the feasibility of building a robust machine learning model for sleep stage classification. This approach offers a practical, accessible alternative to traditional clinical polysomnography (PSG).

## Key Features
* **Comprehensive Data Processing:** Includes data synchronization, cleaning, and advanced feature engineering.
* **Extensive Model Evaluation:** Compares multiple machine learning models across various feature combinations.
* **High Performance:** The final model, utilizing a Random Forest classifier trained on all available features, achieves approximately **92% accuracy**.
* **Real-World Applicability:** Designed to be entirely non-invasive and highly suitable for integration with commercial wearable technology.

## Dataset
This project utilizes the **Sleep-Accelerometry Dataset**, which provides synchronized records of heart rate, accelerometry, step counts, and corresponding sleep stage labels.

## Usage
To execute the complete data pipeline and train the final model using the full feature set, run the following command in your terminal:

```bash
python sleep_Predict.py
