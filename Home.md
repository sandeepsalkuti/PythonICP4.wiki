**PythonICP4!!!**
***

In this class we dealt with introduction to machine learning like supervised, unsupervised and reinforcement learning the introduction to classification algorithms like KNN algorithm, Naive Bayes, Support Vector Machine with some use cases to get hands-on experience.

***

**### Problem1: find the correlation between ‘survived’(target column) and ‘sex’ column for the Titanic use case in class.Do you think we should keep this feature?**

**### Solution:**
Using Pandas read the use case data and mapped the 'Sex' column categorical values to numerical values then found correlation of Survived column against Sex column using corr() function. Below is the screenshot attached of working code and output.

![](https://github.com/sandeepsalkuti/PythonICP4/blob/master/ICP4pycharm/screenshots/corr.JPG)

Below is the screenshot for each individual fields correlation values like percentage of females and males survived.

![](https://github.com/sandeepsalkuti/PythonICP4/blob/master/ICP4pycharm/screenshots/corr1.JPG)

**By including Sex column in the dataset helps us to better analyze the percentage of males and females survived in the Titanic use case.**

***

**### Problem2: Implement Naïve Bayes method using scikit-learn library.Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd.Use train_test_split to create training and testing part.Evaluate the model on testing partusing score and classsification report.**

**### Solution:**
In this initially imported basic libraries like pandas and scikit learn library then read csv file for data and for training the model dropped a column named 'Type' and assigned to X and used column 'Type' and assigned to y then using train_test_split splitted the data to training set(80%) and testing set(20%). Imported gaussianNB method and fitted our train data to it and predicted using test data. At the end accuracy is found using accuracy_score on test and predicted data and classification report is generated similarly. Below is screenshot attached of working code and output.

![](https://github.com/sandeepsalkuti/PythonICP4/blob/master/ICP4pycharm/screenshots/naive.JPG)

***

**### Problem3: Implement Linear SVM method using scikit-learn library.Use dataset available in https://umkc.box.com/s/ea6wn1cidukan67t02j60nmp1ljln3kd.Use train_test_split to create training and testing part.Evaluate the model on testing partusing score and classsification report.**

**### Solution:**
This task is performed same as task 2 but used SVM algorithm to check the accuracy score. In SVM we used linear model and fitted our training data to it and predicted using testing data.Accuracy score and classification reports are generated at the end.Below is the screenshot attached of working code and output.

![](https://github.com/sandeepsalkuti/PythonICP4/blob/master/ICP4pycharm/screenshots/svm.JPG)

**Comparing Naive Bayes and SVM model we achieved better accuracy for SVM than Naive Bayes algorithm. As Naive Bayes algorithm depends on independent features whereas SVM looks for interactions among them to certain degree. So by looking at data set given SVM suits well.**