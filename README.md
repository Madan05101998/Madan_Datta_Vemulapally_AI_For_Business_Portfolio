# Applied AI Solutions for Business and Technology<br>
**Madan Datta Vemulapally**<br>
**CIS 5523 | SBU Worldwide Campus**<br>
**Project 8: AI for Business Portfolio**<br>

## Portfolio Overview<br>
This portfolio presents seven completed course projects in applied machine learning. The projects cover housing analysis, classification, support vector machines, decision trees, dimensionality reduction, artificial neural networks, and natural language processing. Together, they demonstrate my developing skills in preparing data, building models, evaluating predictions, visualizing results, and connecting technical findings to business problems.<br>

## Reflection Section<br>
### What I Learned Across All Modules<br>
Across the course, I learned to view machine learning as a complete workflow: understand the problem, explore the data, prepare features, train suitable models, evaluate results, and explain limitations. The Machine Learning Review introduced this process through California housing analysis, geographical visualizations, regression models, and model search. It helped me understand how exploratory analysis and baseline comparisons support better modeling decisions.<br>

The Classification project taught me that high accuracy can be misleading when classes are imbalanced. Evaluating MNIST digit classifiers helped me distinguish precision, recall, F1-score, and ROC-AUC, and understand how decision thresholds change the types of errors a model makes. The Support Vector Machines project reinforced the importance of scaling features and tuning C and gamma. The tuned RBF SVM classified 44 of 45 held-out wine samples correctly, achieving 97.78% test accuracy.<br>

The Decision Trees project helped me understand model complexity, overfitting, and ensemble learning. A tuned tree achieved 85.95% test accuracy on the noisy moons dataset, while a manually constructed majority-vote ensemble of 1,000 trees achieved 87.30%. This comparison showed how combining predictions can reduce the impact of individual model errors.<br>

Dimensionality Reduction taught me that fewer features do not automatically produce a better model. PCA reduced MNIST from 784 features to 154 components while retaining 95.02% of training variance. SGD test accuracy improved from 87.40% to 89.59%, while Random Forest accuracy decreased from 97.05% to 94.88%. Comparing PCA, t-SNE, and other projections also helped me distinguish data visualization from predictive evaluation.<br>

The Artificial Neural Networks project introduced network architecture, image normalization, learning-rate experiments, optimization, early stopping, checkpoints, and training visualization. The selected model achieved 98.07% accuracy on the held-out MNIST test set. In Natural Language Processing, I combined SMS cleaning, Bag-of-Words features, and a neural network to achieve 98.43% test accuracy. Examining its confusion matrix showed why both missed spam and incorrectly blocked legitimate messages matter.<br>

### Skills I Developed<br>
I developed practical experience with Python, NumPy, pandas, scikit-learn, Matplotlib, TensorFlow/Keras, and notebook-based analysis. My data preparation skills include feature scaling, pixel normalization, tokenization, stopword removal, duplicate-message removal, and fitting transformations on training data. I practiced cross-validation, grid search, randomized search, hyperparameter interpretation, and separating training, validation, and test data.<br>

I strengthened my ability to evaluate models using RMSE, accuracy, precision, recall, F1-score, ROC-AUC, confusion matrices, and learning curves. I also practiced communicating findings through maps, scatterplots, decision tree diagrams, decision boundaries, dimensionality reduction plots, and prediction comparisons. The SMS project included an interactive notebook interface for classifying new messages using the same preprocessing and fitted vocabulary.<br>

### Strongest Projects<br>
I would highlight Decision Trees and Natural Language Processing. The Decision Trees project provides a clear comparison between a tuned model and a majority-vote ensemble, supported by test results and visualizations. The NLP project brings together preprocessing, feature extraction, neural network training, evaluation, and an interactive classifier. Both projects helped me explain how technical choices affect useful outcomes.<br>

### Preparation for Real-World Machine Learning Tasks<br>
These projects provide a foundation for approaching business problems systematically. I learned to define a prediction target, examine data quality, establish a baseline, compare methods, and choose evaluation measures that reflect the consequences of errors. For example, a spam filter must balance detecting unwanted messages with protecting legitimate communication. Housing prediction requires interpreting error in the units of property value.<br>

I also learned to consider interpretability, computational cost, and generalization alongside accuracy. This portfolio represents academic project experience and continued learning. My next steps are to strengthen reproducibility, work with unfamiliar datasets, and develop deployment and monitoring skills before applying models in operational settings.<br>

## AI Statement<br>
I used Generative AI tools, including ChatGPT and Google Colab's Gemini, to assist with these projects. AI support included generating and revising portions of Python code, troubleshooting errors and missing imports, explaining machine learning concepts, creating visualizations, and drafting or improving explanations and reflections. Examples include assistance with the digit-3 classifier, SVM scaling explanations, decision tree visualizations, dimensionality reduction analysis, and SMS preprocessing and evaluation. ChatGPT also helped organize and draft this portfolio README. AI contributed to both code and written content, as described in the individual project statements. I remain responsible for reviewing the work, interpreting the saved outputs, understanding the methods and limitations, and accurately acknowledging the assistance used.<br>

## Projects Completed in This Course<br>
### Project 1 Chapter 1: Machine Learning Review<br>
California housing analysis using geographical visualizations, correlations, regression models, cross-validation, and hyperparameter search. This project introduces the machine learning workflow and the interpretation of prediction error.<br>

### Project 2 Chapter 3: Classification<br>
Binary classification of handwritten MNIST digits, including digit-5 and digit-3 tasks. The notebook examines class imbalance, confusion matrices, precision, recall, F1-score, ROC curves, and classifier comparisons. The digit-3 task achieved 95.83% accuracy using out-of-fold predictions.<br>

### Project 3 Chapter 5: Support Vector Machines<br>
Wine classification with linear and RBF SVMs, feature scaling, and randomized hyperparameter search. The tuned RBF model achieved 97.78% held-out test accuracy.<br>

### Project 4 Chapter 6: Decision Trees<br>
Decision tree tuning on a noisy moons dataset, tree and decision-boundary visualization, and a majority-vote ensemble. Test accuracy increased from 85.95% for the tuned tree to 87.30% for the ensemble.<br>

### Project 5 Chapter 8: Dimensionality Reduction<br>
PCA-based MNIST compression and model comparisons, together with t-SNE and other low-dimensional visualizations. The project demonstrates that the effect of reducing dimensionality depends on the model and evaluation goal.<br>

### Project 6 Chapter 10: Artificial Neural Networks<br>
MNIST classification using TensorFlow/Keras and a feedforward network with 300- and 100-neuron hidden layers. The project includes a learning-rate experiment, early stopping, model checkpoints, learning curves, and TensorBoard, with 98.07% held-out test accuracy.<br>

### Project 7 Chapter 16: Natural Language Processing<br>
SMS spam classification using text preprocessing, a training-only Bag-of-Words vocabulary, and a Dense neural network. The model achieved 98.43% accuracy on 1,019 test messages, with 3 legitimate messages incorrectly flagged and 13 spam messages missed. The notebook includes a prediction table, workflow diagram, and interactive classifier.<br>

## Link to the Project Notebooks<br>
[Link to Projects on Google Drive — AI_For_Business](https://drive.google.com/drive/folders/1YC2L3UJh4FOJHS-HAIyMtonuMIQDvIVb?usp=sharing)<br>
The Google Drive folder contains the final Project 1 PDF report and the completed notebooks for Projects 2–7.<br>
