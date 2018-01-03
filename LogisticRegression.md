Logistic regression is a statistical method for analyzing a dataset in which there are one or more independent variables that determine an outcome.The outcome is binary either 1 or zero.

logit = b0+b1X1+b2X2.............................bkXK.

I took the dataset which contains the user we need to decide whether he buys or not
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/LogisticRegression/documentation/classification-preprocessing/data.PNG]]
Independent:
Age, EstimatedSalary[I just consider the Age and EstimatedSalary]
Dependent:
Purchased
Subsetting the data
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/LogisticRegression/documentation/classification-preprocessing/subsetting.PNG]]<br>                                                                                 </br>
Scale them according
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/LogisticRegression/documentation/classification-preprocessing/scale.PNG]]<br>                                                                                       </br>
I split the data into training set and test sets
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/LogisticRegression/documentation/classification-preprocessing/train.PNG]]<br>                                                                                      </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/LogisticRegression/documentation/classification-preprocessing/test.PNG]]<br>                                                                                       </br>
                                                                                 




