# Adding Custom Functions

---

## Loss Functions
Loss functions are stored in an Object value named `'lossfuncs'`. To add your own function, add a new Object property referencing the function you want to add.
```js
lossfuncs.name = function;
```

Here's an example with the pre-existing 'mse' loss function:

```js
const dn = require('dannjs');     //nodejs only
const lossfuncs = dn.lossfuncs;   //nodejs only

lossfuncs.mse = function mse(predictions,target) {
    let sum = 0;
    let n = target.length;

    for (let i = 0; i < n; i++) {
        let y = target[i];
        let yHat = predictions[i];
        sum += Math.pow(y - yHat,2);
    }

    return sum/n;
}
```
<br/>

### Function arguments
A standard loss function takes two arguments to evaluate the resulting loss of the model.

* predictions <br/>
The predicted output of the model as an array.
<br/>

* target <br/>
The desired output of the model as an array.
<br/><br/><br/>

---

## Pool Functions
Pool functions are stored in an Object value named `'poolFuncs'`. To add your own function, add a new Object property referencing the function you want to add.

```js
poolFuncs.name = function;
```

Here's an example with the pre-existing 'avgpool' pool function under a different name:

```js
const dn = require('dannjs');     //nodejs only
const poolFuncs = dn.poolFuncs;   //nodejs only

poolFuncs.myCustomFunc = function (arr) {
    let sum = 0;
    let len = arr.length;
    for (let i = 0; i < len; i++) {
        sum += arr[i];
    }
    return sum/len;
}

const layer = new Layer('myCustomFuncpool', 9, 2, 1);
```
To use this function in a pool layer you need to specify the type as `'functionName'` + `'pool'`.

<br/>

### Function arguments
A pool function is used to select/compute a value out of an array.

* array <br/>
An array used to compute a numeric value as an output.
<br/>

* returns <br/>
A numeric value
<br/><br/><br/>

---


## Activations Functions
Similarly to Loss & pool functions, Activation functions are stored in an Object value named `'activations'`. In order to backpropagate the model, you'll need to add the derivative of your activation function under the same name with a `'_d'` added to it.

```js
activations.name = function;
activations.name_d = function;
```                  

Here's an example with the pre-existing 'sigmoid' activation function:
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

### Function arguments
A standard activation function takes one argument.

* x <br/>
The value to be passed through the function.
<br/>

* returns <br/>
An output value.


<br/><br/><br/><br/><br/><br/><br/>
