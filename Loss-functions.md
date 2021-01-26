loss functions written below are provided as default by dannjs, see [how to add more](https://github.com/matiasvlevi/Dann/wiki/Adding-custom-loss-functions)

These functions are represented below with `yhat` being the dannjs model predictions and `y` being the target values. The value `n` represents the length of the model's output array.

<br/>

### bce
Binary Cross Entropy Loss. This function is common in machine learning especially for classification tasks.

Definition:

<img src="https://latex.codecogs.com/svg.latex?\%20{\color{white} H(y,\hat{y}) =-\frac{1}{n}\sum\limits_{i=0}^n \left ( y_i\log(\hat{y_i})+(1-y_i)\log(1-\hat{y_i }) \right)}" />

<br/><br/>

### mse
Mean Squared Error, this is one of the most commonly used loss functions in deep learning. This function determines a loss value by averaging the square of the difference between the predicted and desired output. It is also the default value for a Dannjs model.

Definition:

<img src="https://latex.codecogs.com/svg.latex?\%20{\color{white} H(y,\hat{y}) =\frac{1}{n}\sum\limits_{i=0}^n \left ( y_i- \hat{y_i } \right )^2}" />

<br/><br/>

### mce
Mean Cubed Error, this is an experimental function. The aim is to let the loss value have more gradient with near 0 values, cubing a number can output a negative value this explains the `|x|`.

Definition:

<img src="https://latex.codecogs.com/svg.latex?\%20{\color{white} H(y,\hat{y}) =\frac{1}{n}\sum\limits_{i=0}^n \left  |y_i- \hat{y_i } \right|^3}" />

<br/><br/>

### rmse
Root Mean Squared Error, this function is the root of an mse output.

Definition:

<img src="https://latex.codecogs.com/svg.latex?\%20{\color{white} H(y,\hat{y}) =\sqrt{MSE(y,\hat{y})}" />

<br/><br/>

### mae
Mean Absolute Error, this function determines the loss value by averaging the absolute difference between predicted and desired output.

Definition:

<img src="https://latex.codecogs.com/svg.latex?\%20{\color{white} H(y,\hat{y}) =\frac{1}{n}\sum\limits_{i=0}^n \left | y_i- \hat{y_i } \right |}" />

<br/><br/>

### mbe
Mean Bias Error, this function determines a loss value by averaging the raw difference between the predicted and desired output. The output of this function can be negative, which makes this function less preferable than others.

Definition:

<img src="https://latex.codecogs.com/svg.latex?\%20{\color{white} H(y,\hat{y}) =\frac{1}{n}\sum\limits_{i=0}^n \left ( y_i- \hat{y_i } \right )}" />

<br/><br/>

### lcl
Log Cosh Loss, this function determines a loss value by averaging the  of the difference between the predicted and desired output.

Definition:

<img src="https://latex.codecogs.com/svg.latex?\%20\color{white}H(y,\hat{y})%20=\frac{1}{n}\sum\limits_{i=0}^n%20\log{(\cosh{\left%20(%20y_i-%20\hat{y_i%20}%20\right%20)})}" />

<br/><br/>
