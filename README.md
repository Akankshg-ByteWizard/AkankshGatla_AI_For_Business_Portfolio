# Applied AI Solutions for Business and Technology<br>
**Akanksh Gatla**<br>

---

## Reflection<br>

### What I learned across all modules<br>
This course walked me through the full machine learning workflow, one chapter at a time. The first module was a review of the basics, like the difference between supervised and unsupervised learning and why a model always has to be tested on data it hasn't seen before.<br>
After that I built a classifier for handwritten digits on MNIST and found out that accuracy alone can be misleading, so precision, recall, the confusion matrix and the ROC curve matter just as much.<br>
The SVM project on the Wine dataset showed me how important feature scaling is. The model wouldn't even converge without it, and it jumped to about 97.7% accuracy once the data was scaled.<br>
With decision trees I saw how Gini impurity decides each split, and how 1,000 small trees voting together turn into a Random Forest that beats a single tree.<br>
In the dimensionality reduction project I used PCA to shrink MNIST's 784 features while keeping 95% of the variance, and t-SNE to see the digits form clusters in 2D.<br>
The last two projects moved into deep learning. I trained a Keras neural network on MNIST that reached about 98% accuracy, and then built an SMS spam detector using NLP.<br>

### Skills I developed<br>
- **Data preprocessing:** cleaning data, scaling features, splitting into training, validation and test sets, and cleaning text (lowercasing, removing punctuation and stopwords, tokenizing)<br>
- **Building models:** SGD, SVM, Decision Tree and Random Forest classifiers in Scikit-Learn, and neural networks with Keras and TensorFlow<br>
- **Model tuning:** GridSearchCV, RandomizedSearchCV, cross-validation, finding a good learning rate, and early stopping<br>
- **Evaluation:** accuracy, precision, recall, F1-score, confusion matrices and ROC curves<br>
- **Visualization:** decision boundaries, decision tree diagrams, learning curves, t-SNE plots, TensorBoard and Graphviz flowcharts<br>
- **Problem solving:** working in Google Colab and figuring out why code breaks and how to fix it<br>

### How these projects prepare me for real-world ML tasks<br>
Every project followed the same steps a real machine learning job does: get the data, clean it, pick a model, tune it, and then check whether it actually works on new data.<br>
Along the way I learned not to trust a single number, to keep an eye out for overfitting, and to think about what each kind of mistake costs. For example, letting a spam message through is a lot less harmful than blocking a real message from a customer.<br>
I also had to explain my results in plain words in every notebook, which is a big part of working with business teams who aren't technical.<br>
I now feel comfortable taking a business problem, like predicting customer churn or flagging fraud, and turning it into a working model.<br>

### AI Statement<br>
I used generative AI tools like a study partner throughout these projects. When my code broke, for example because of missing imports or commands that didn't work in Colab, I used AI to understand the error and how to fix it. I also used it to help write the code for extra visualizations, like the decision tree diagram, the neural network drawing and the Graphviz flowchart, and to explain concepts I found confusing in simpler words. I ran every notebook myself and went through the results before writing my answers. Using AI this way helped me learn faster, but it also taught me to check its output carefully, because understanding why the code works matters more than just getting it to run.<br>

---

## Projects completed in this course:<br>
Project 1 Chapter 1: Machine Learning Review<br>
Project 2 Chapter 3: Classification<br>
Project 3 Chapter 5: Support Vector Machines<br>
Project 4 Chapter 6: Decision Trees<br>
Project 5 Chapter 8: Dimensionality Reduction<br>
Project 6 Chapter 10: Artificial Neural Networks<br>
Project 7 Chapter 16: Natural Language Processing<br>

## Link to the Project Notebooks:<br>
[Link to Project on Google Drive](https://drive.google.com/drive/folders/1tZbfvcFY_qmucFe54qidL9NFamcJE3td)<br>
