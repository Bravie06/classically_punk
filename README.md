# Welcome to Classically Punk
***

## Task
The challenge is to build an intelligent system that automatically classifies music into different genres by analyzing audio signals. Unlike humans who listen to music, computers must "read" and extract meaningful patterns from complex audio data. The problem involves handling large datasets (1.2GB+), extracting relevant acoustic features, and building a robust multi-variable linear regression model that can distinguish between 10 different music genres with high accuracy.

## Description
This project implements a complete machine learning pipeline using Python and the GTZAN dataset. The solution extracts 53 audio features from each music file using librosa, including spectral characteristics (centroid, bandwidth, rolloff), rhythmic features (tempo, zero-crossing rate), timbral features (MFCCs), and energy metrics (RMS). A multivariate logistic regression classifier is trained on these features to predict genre labels. The pipeline includes comprehensive data visualization, statistical analysis, and model evaluation with confusion matrices and feature importance rankings to ensure production-ready performance.

## Installation
Ensure you have Python 3.8+ installed, then install the required dependencies:
bashpip install numpy pandas librosa matplotlib seaborn scikit-learn
Download the GTZAN dataset and place it in a folder named genres_original in your project directory:
project/
├── music_genre_classifier.py
└── genres_original/
    ├── blues/
    ├── classical/
    ├── country/
    └── ...

## Usage
Run the complete classification pipeline with:
bashpython music_genre_classifier.py
The script will automatically:

Extract features from all audio files in the dataset
Generate visualization plots (PNG files)
Train the classification model
Display accuracy metrics and classification reports
Save processed data to processed_music_data.csv
correlation_matrix.png - Feature correlation heatmap
genre_distribution.png - Dataset balance visualization
feature_distributions.png - Feature patterns by genre
confusion_matrix.png - Model prediction accuracy
feature_importance.png - Most influential features
processed_music_data.csv - Extracted features dataset

### The Core Team

DONGMO KENFACK BRAYANNE 
<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
