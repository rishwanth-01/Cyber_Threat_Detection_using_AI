🛡️ Cyber Threat Detection Based on Artificial Neural Networks Using Event Profiles

A deep learning-based AI-SIEM system for automated cyber threat detection using event profiling and multiple neural network architectures.


📖 Overview
This project implements an AI-SIEM (Artificial Intelligence – Security Information and Event Management) system that converts collected security events into individual event profiles and applies deep learning methods to detect cyber threats with high accuracy.
The system compares the performance of deep learning models (LSTM, CNN) against five conventional machine learning algorithms (SVM, KNN, Random Forest, Naïve Bayes, Decision Tree) on the NSL-KDD benchmark dataset.

Bachelor of Technology – Computer Science & Engineering
GITAM School of Technology, GITAM (Deemed to be University), Hyderabad – April 2024
Guide: Dr. K. Santosh Chandra Rao, Assistant Professor, Dept. of CSE


✨ Key Features

TF-IDF Feature Extraction – Converts raw network event data into meaningful feature vectors
Event Profiling – Groups security events into structured profiles for pattern analysis
Deep Learning Models – LSTM and CNN architectures for threat classification
Multi-Algorithm Comparison – Benchmarks against SVM, KNN, Random Forest, Naïve Bayes, and Decision Tree
GUI Interface – Tkinter-based desktop application for step-by-step execution
Comparison Graphs – Visual accuracy, precision, recall, and F-measure plots across all algorithms


🏗️ System Architecture
Dataset
   │
   ▼
Select & View Dataset ──► Feature Extraction (TF-IDF)
   │                              │
   ▼                              ▼
Data Preprocessing         Classification (LSTM / CNN / SVM / KNN / RF / NB / DT)
   │                              │
   ▼                              ▼
Train / Test Split ────► Prediction ──► Result Generation
Pipeline Modules
StepModuleDescription1Data ParsingLoads dataset and parses into raw event model2TF-IDFConverts raw data into event vectors with normal/attack signatures3Event ProfilingSplits data into 80% train / 20% test sets4Neural Network ProfilingTrains LSTM and CNN models and evaluates metrics5Conventional MLRuns SVM, KNN, RF, NB, DT for comparison

📊 Results Summary
AlgorithmAccuracyCNN~99% ✅LSTM~94%Random Forest~77%SVM~83.5%Naïve Bayes~67%KNN~71.3%Decision Tree~53.25%

CNN achieves the highest accuracy and precision among all evaluated algorithms.


🗂️ Project Structure
CyberThreatDetection/
│
├── CyberThreatDetection.py   # Main GUI application
├── test.py                   # Standalone SVM test script
├── run.bat                   # Windows launcher
├── requirements.txt          # Python dependencies
│
└── datasets/
    ├── kdd_train.csv          # NSL-KDD training dataset
    └── kdd_test.csv           # NSL-KDD test dataset


🚀 Getting Started
1. Clone the Repository
bashgit clone https://github.com/your-username/CyberThreatDetection.git
cd CyberThreatDetection
2. Set Up Python Environment (Anaconda recommended)
bashconda create -n py35 python=3.5 anaconda
conda activate py35
pip install -r requirements.txt
3. Run the Application
Windows:
bashrun.bat
Or directly:
bashpython CyberThreatDetection.py

🖥️ How to Use (GUI Walkthrough)

Upload Train Dataset – Load kdd_train.csv from the datasets folder
Run Preprocessing TF-IDF Algorithm – Convert raw data to TF-IDF feature vectors
Generate Event Vector – Create train/test split (80% / 20%)
Neural Network Profiling – Train LSTM and CNN models (may take several minutes)
Run SVM / KNN / RF / NB / DT – Execute conventional ML algorithms for comparison
View Graphs – Click Accuracy / Precision / Recall / FMeasure Comparison Graph buttons


🧠 Algorithms Implemented
Deep Learning

LSTM (Long Short-Term Memory) – Sequential model with dropout regularization
CNN (Convolutional Neural Network) – Dense network with ReLU activations and softmax output

Conventional Machine Learning

Support Vector Machine (SVM)
K-Nearest Neighbors (KNN)
Random Forest (RF)
Naïve Bayes (NB)
Decision Tree (DT)


📚 Dataset
NSL-KDD Dataset
A widely-used benchmark for network intrusion detection, containing labeled network connection records with both normal traffic and various attack types:

normal – Benign traffic
neptune, satan, smurf, pod, back, teardrop, nmap, ipsweep, portsweep, warezmaster, warezclient, guess_passwd, ftp_write, multihop, rootkit, buffer_overflow, imap – Attack categories

Training set: 9,999 records | Split: 7,999 train / 2,000 test
