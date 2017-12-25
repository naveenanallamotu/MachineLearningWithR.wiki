<h3> polynomialRegression </h3>
It is a form of linear regression which given the relationship between the response(y) variable and the predictor but in this case, the  y is modeled as cubic or nth order degree.

the equation is followed as

Y = b0 +b1X +b2X^2 +b3X^3.........bkX^k
with this improvement, we reduced the bais....(linear regression) so that we have better results than linear regression.

Implementation.
The data I took is salary database of the company. It consists of the position of employee and their salary with data I am trying to predict the salary of an intermediate level employee salary. who is having the 6.5 years of experience.

As I took the very small dataset, Splitting of data into test and train sets.<br>                                  </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/randomfroestReg/documentation/data.PNG]]<br> </br>
<b>Independent variable is level</b><br>                                                                            </br>                       
<b> dependent variable is salary</b><br>  
for polynomial regression, we need to multiple x^2 and X^3 values to the equation after that the dataset becomes as follow
<br>                                                                                                               </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/polynomailreg/documentation/polynomailadding.PNG]]
Now we need to apply the regression and  following is the code <br>                                                </br>
<br>                                                                                                               </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/polynomailreg/documentation/code.PNG]]<br>   </br>
Predicting the value of the 6.5 years.<br>                                                                          </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/polynomailreg/documentation/predict.PNG]]<br></br>
predicted values of both linear and polynomial regression. <br>                                                  </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/polynomailreg/documentation/perdicted%20value.PNG]]
Comparing the visual graph of both linear and polynomial regression<br>                                            </br>
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/polynomailreg/documentation/linearmodel.PNG]]
[[https://github.com/naveenanallamotu/MachineLearningWithR/blob/master/polynomailreg/documentation/polymodel.PNG]]
