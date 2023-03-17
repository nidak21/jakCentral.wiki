## Overview of the Model Development Tuning Process
The process of developing a ML model to solve a problem is typically an iterative process of running **tuning experiments** to compare the results of different preprocessing steps, different models, different model parameters until you find something that works well on your validation set. You then run your trained model on your test set to predict how it will work on future unknown samples.

![MLmodelDevProcess](https://user-images.githubusercontent.com/2266300/225987320-c635688a-8084-4a95-b062-c2c7af9490ea.jpg)

## Terminology
|Term| Definition|
|----|-----------|
|model| a ML algorithm/approach for a particular ML problem. May be trained or not. E.g., support vector machine model, gradient boosted decision tree model, deep learning model, etc.|
|tuned model| a model that has had its parameters/options tuned/chosen for best results on a data set (the params have been chosen, but it may not be trained)|
|trained model|a tuned model that has been trained on a specific training set and can be used for make predictions on samples|
|sample| an object/record that can be used for training or can be predicted by a trained model. E.g., the text from an article & any associated data (journal, date, etc.)|
|preprocessing| modifying samples in preparation for model training or prediction, e.g., finding figure text, text transformations (e.g., mapping cancer cell line names to "cell_line"), word stemming, ...|
|class (name)| The name of a class a sample may belong to in a given classification problem. e.g., discard/keep. Sometimes in sklearn this is also called a "label"|
|y-value| 0/1 value that corresponds to a class name (e.g., discard = 0, keep = 1)|
|classified sample| a sample that is known to belong to a specific class in a classification problem. (e.g., a reference that has been set to "discard" by a curator or one that has been selected for curation and is a "keep")|
|feature| a numeric attribute of a sample. In text problems, typically this is a frequency of a given word/term in a sample. All the samples in a ML problem have the same set of features|
|feature matrix| a matrix of numbers where the rows represent the samples, the columns are the features for the samples|
|Pipeline (in sklearn)| the source code of a model: an sklearn object that defines the steps to classify samples. Typically consists of vectorizer and classifier steps.|
|vectorizer (in sklearn)| an sklearn object that translates a document (text) into a feature matrix of numbers, e.g., word frequencies, that a model can operate on. Typically the first step in a Pipeline|
|classifier (in sklearn)| an sklearn object that takes a vectorized data set and makes classification predictions|
|training set| A set of classified samples used to train a model so it can be used for future predictions.|
|validation set| A set of classified samples used to evaluate a model during tuning.|
|test set| A set of classified samples used to evaluate a trained model.|
