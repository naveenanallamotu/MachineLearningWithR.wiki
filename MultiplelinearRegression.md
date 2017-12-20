Multiple linear regression is all extension to simple linear regression instead of one independent  variable we are having  multiple independent variables
Equation modifies into 
Y= b0 + b1X1 + b2X2.............bnXn<br>                                                                            </br>
To build this model we are having different techniques
* All-In
* Forward selection
* Backward Elimination
* Bidirectional Elimination
* Score comparison
Here I choose Backward Elimination to implement multiple linear Regression
<h3>Implementation</h3>
Importing the data set I choose the Startups dataset
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/multiplereg/documentation/data.PNG]]
<h3>Independent variable X</h3>
R.n.d.spend, administration, marketspend,state
<h3>Dependent variable Y </h3>
profit
<h3>Encoded them into dummay variable</h3>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/multiplereg/documentation/encoded.PNG]]
<b>code</b>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/multiplereg/documentation/code.PNG]]
<b>summary<b>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/multiplereg/documentation/summary.PNG]]
                                                                                            
