# Multi-Model Ensemble for Noisy Data Classification

This project predicts whether a Titanic passenger survived, using the raw uncleaned Titanic dataset.

I trained three models: Decision Tree, Naive Bayes and SVM. I tested them with 5-fold stratified cross-validation and compared accuracy, precision, recall and F1. The default Decision Tree overfit, so I fixed it with pruning chosen by grid search. I then used Bagging as the ensemble method and compared it with the single models.

Files in this repo:
titanic.ipynb : the full code with outputs and confusion matrices
Titanic Ensemble Report.pdf : the 2-page report

How to run: put all files in one folder, open the notebook in Jupyter or Google Colab, and run all cells from top to bottom.

Libraries needed: pandas, numpy, scikit-learn, matplotlib.
