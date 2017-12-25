Decision tree builds regression or classification models in the form of a tree structure. It brakes down a dataset into smaller and smaller subsets while at the same time an associated decision tree is incrementally developed. The final result is a tree with decision nodes and leaf nodes.Decision trees can handle both categorical and numerical data.
Implementation.<br>                                                                                                  </br>
The data I took is salary database of the company. It consists of the position of employee and their salary with data I am trying to predict the salary of an intermediate level employee salary. who is having the 6.5 years of experience.
As I took the very small dataset, Splitting of data into test and train sets.<br>                                    </br>                                            
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/Decisiontree(Regression)/documentation/data.PNG]]
<b>Independent variable is level</b><br>                                                                            </br>                       
<b> dependent variable is salary</b><br>                                                                             </br>
Now we need to apply the regression to the following is the code <br>                                               </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/Decisiontree(Regression)/documentation/code.PNG]]

Predicting the value of the 6.5 years.<br>                                                                          </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/Decisiontree(Regression)/documentation/Y_pred.PNG]] <br>                                                                                                    </br>
visualizing the results of the regression<br>                                                                       </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/Decisiontree(Regression)/documentation/Rplot01.png]]

Note:
Decision tree doesn't suit the small data sets, thee might be a chance of overfitting of the data. 
