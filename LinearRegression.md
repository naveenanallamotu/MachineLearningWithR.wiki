LinearRegression is a simple model which attempts to build relationships between a dependent variable and single independent variable  <br>                                                                                           </br>
We usually write  linear regression line in the form Y = b0 + b1X,
  where X is the explanatory variable and <br>                                                                       </br>
  Y is the dependent variable. <br>                                                                                 </br>
The slope of the line is b1, and b0 is the intercept (the value of y when x = 0).<br>                                </br>    
for examples, we can estimate the salary of the person using YearsExperinces and import and data and did some preprocessing on that  <br>                                                                                          </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/linearreg/documentation/Rlinear1.PNG]]
<h3>Indepedent variable, X</h3>
YearsExperince

<h3>dependent variable, Y</h3>
Salary <br></br>
Here we are trying to find the regression between those two variables before that I did some preprocessing
I split them into test and train set to build the regression model
 <br></br>
Now its time to build the regression model, with lm function 
Regressor <- lm(formula = Salary ~ YearsExperience , data = traning.set)
# predecting the test results<br>                                                                                  </br> 
y_pred = predict(Regressor, newdata = test.set)<br>                                                                 </br>                                                                       
#predecting the train result<br>                                                                                    </br>
y_pred2 = predict(Regressor, newdata = traning.set) <br>                                                           </br>
 I build regressor for the train data with use of both dependent variables and Independent variables
With regressor, I try to predict the test values of salary with test values of YearsExperince
#predicting the new observation
y_pred = predict(Regressor, newdata = test.set)<br>                                                                 </br>  
Now I am plotting the regression model using <b>ggplot</b> library <br>                                          </br>
<h3> code for visulization</h3>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/linearreg/documentation/Rvisual.PNG]]
we need to scatter the train set in the graph <br>                                                              </br>
Now plot the line regression line with x_train and x_predicted values from the regeressor<br>                   </br>
and we need to label according to the need
and similar steps were followed even to plot the test values
below is the output
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/linearreg/documentation/Rlinear2.PNG]]
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/linearreg/documentation/Rlinear3.PNG]]



