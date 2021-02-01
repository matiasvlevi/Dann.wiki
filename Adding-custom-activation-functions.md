[Back to Home](https://github.com/matiasvlevi/Dann/wiki)
<br/>

Similarly to Loss & pool functions, Activation functions are stored in an Object value named `activations`. In order to backpropagate the model, you'll need to add the derivative of your activation function under the same name with a `'_d'` added to it.

```js
activations.name = function;
activations.name_d = function;
```                  

Here's an example with the pre-existing `'sigmoid'` activation function:
```js
const dn = require('dannjs');         //nodejs only
const activations = dn.activations;   //nodejs only

activations.sigmoid = function sigmoid(x) {
    return 1/(1+Math.exp(-x));
}

activations.sigmoid_d = function sigmoid_d(x) {
    let x1 = activations.sigmoid(x);
    return x1 * (1 - x1));
}      
```

#### Function arguments
A standard activation function takes one argument.

* x <br/>
The value to be passed through the function.
<br/>

* returns <br/>
An output value.


<br/><br/><br/><br/><br/><br/><br/>
