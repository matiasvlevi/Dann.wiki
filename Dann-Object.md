
#### Contructor( inputSize , outputSize )
When you create a neural network, you need to specify the size of the input & output layers.

```js
const nn = new Dann(2,2);
```
<br/>

### Object Properties
* arch <br/>
This value represents the architecture of the model in the form of an array.
<br/>

* lr <br/>
This defines the learning rate of the model. This value is set to `0.001` by default.
<br/>

* epoch <br/>
This is an empty value. This is meant for you to increase whenever you have completed one epoch. This serves as a way to save the number of epochs along with the weights in the dannData.json file.
<br/>

* loss <br/>
This is the most recent loss value of the model. If the model has never been trained before, this value will be set to 0.
<br/><br/>

### Example

Here is a neural network training to solve XOR:
```js
const Dann = require('dannjs').dann;  //nodejs only

// XOR neural network
const nn =  new Dann(2,1);
nn.addHiddenLayer(4,'tanH');
nn.outputActivation('sigmoid');
nn.makeWeights();
nn.lr = 0.1;

// feeding data to the model before training
nn.feedForward([0,0],{log:true});

// training the model
const epoch = 10000;
for (let e = 0; e < epoch; e++) {
    nn.backpropagate([0,0],[0]);
    nn.backpropagate([1,1],[0]);
    nn.backpropagate([0,1],[1]);
    nn.backpropagate([1,0],[1]);
}

// feeding data to the model after training
nn.feedForward([0,0],{log:true});
```

<br/><br/>
# Functions
<br/>


### feedForward( input , options );
This function feeds data through the model to obtain an output.


* input <br/>
Takes an array of inputs to feed forward through the network.

<br/>

* options (optional) <br/>
An object including specific properties.

| Property 	| Type 	| Function 	|
|-	|-	|-	|
| log 	| Boolean 	| If set to true, it will log a report in the console. 	|
| table 	| Boolean 	| If the 'log' option is set to true, setting this value to true will print the arrays of this function in tables. 	|
| decimals | Integer 	| If used, the output of this function will be rounded to the number of decimals specified. 	|
| mode<br>* for development 	| String 	| When gpu support will be implemented, specifing the string 'gpu' as opposed to 'cpu' will run the function on a kernel. This funtionality is not yet implemented 	|

<br/>

* returns <br/>
an array of outputs

<br/>


---


### backpropagate( input , target , options );
Train the model's weights.

* input <br/>
Takes an array of inputs.

<br/>

* target <br/>
Takes an array of desired outputs.

<br/>

* options (optional) <br/>
An object including specific properties.

| Property 	| Type 	| Function 	|
|-	|-	|-	|
| log 	| Boolean 	| If set to true, it will log a report in the console. 	|
| table 	| Boolean 	| If the 'log' option is set to true, setting this value to true will print the arrays of this function in tables. 	|
| saveLoss 	| Boolean 	| Whether or not to save the losses in the neural network object. After a lot of training, carrying loss data in the neural network object gets heavy, this is why it is set to false by default. 	|
| mode<br>* for development 	| String 	| When gpu support will be implemented, specifing the string 'gpu' as opposed to 'cpu' will run the function on a kernel. This funtionality is not yet implemented 	|


<br/>


---


### mutateRandom( range , probability );
This function mutates each weights randomly. This is for Neuroevolution tasks.


* range <br/>
This will multiply with a random number from -range to range and add to each weight.

<br/>

* probability <br/>
The probability of a weight being affected by a random mutation. Ranging from 0 to 1. Setting this value to 1 would mutate all the model's weights.

<br/>


---


### mutateAdd( percent );
This function mutates the weights. This is for Neuroevolution tasks.

* percent <br/>
This will multiply by percent and add to each weight.

<br/>

---

### addHiddenLayer( size , activation );
Adds one hidden layer.

* size <br/>
Layer size, the number of neurons in the layer.

<br/>

* activation <br/>
Takes a string of the activation function's name. If left empty, the activation function will be set to ``'sigmoid'`` by default. See available activation functions [Here](https://github.com/matiasvlevi/Dann/wiki/Activation-functions).

<br/>

---

### makeWeights( min , max );
Creates the weights. This function should be called after all the hidden layers were added. The optional parameters determine the range in which starting weights are going to be set randomly. If no arguments are specified, weights are going to be set in between -1 and 1.

* min (optional) <br/>
The minimum range value.

<br/>

* max (optional) <br/>
The maximum range value.

<br/>

---

### outputActivation( activation );
Sets the activation function of the output

* activation <br/>
Takes a string of the activation function's name. If this function is not called, the activation function will be set to 'sigmoid' by default. See available activation functions [Here](https://github.com/matiasvlevi/Dann/wiki/Activation-functions).

<br/>

---

### setLossFunction( lossfunc );
Set the loss function of the model

* lossfunc <br/>
Takes a string of the loss function's name. If this function is not called, the loss function will be set to 'mse' by default. See available loss functions [Here](https://github.com/matiasvlevi/Dann/wiki/Loss-functions).

<br/>

---

### log( options );
Displays information about the model in the console.

* options (optional) <br/>
An object including specific properties.

| Property 	| Type 	| Function 	|
|-	|-	|-	|
| details 	| Boolean 	| If set to true, the function will log more advanced details about the model. 	|
| decimals 	| integer 	| The number of decimals the logged data is going to have. It is set to 3 by default. 	|
| table 	| Boolean 	| Whether or not we want to print our matrices in the form of a table or Matrix object log. 	|
| gradients 	| Boolean 	| If this is set to true, the the function will log the gradients of the model. 	|
| biases 	| Boolean 	| If this is set to true, the the function will log the biases of the model. 	|
| weights 	| Boolean 	| If this is set to true, the the function will log the weights of the model. 	|
| struct 	| Boolean 	| If this is set to true, the the function will log the structure of the model. 	|
| errors 	| Boolean 	| If this is set to true, the the function will log the errors of the model. 	|
| misc 	| Boolean 	| If this is set to true, the the function will log the loss of the model, the learning rate of the model and the loss function (the learning rate could also be logged as console.log(Dann.lr)). 	|

<br/><br/>

---

### save( name );


##### CDN version
saves a name.json file containing information about the network and its current state. When the function is called, a local file dialogue is opened by the browser.


### save( name );


##### Node version
saves a json file containing information about the network and its current state in ./savedDanns/name/modelData.json. It also saves the losses in ./savedDanns/name/losses.csv if the Dann.recordLoss object property is set to true.

<br/>

---

### load( varname , domID ,callback );


##### CDN version
When this function is called, an input tag requesting a file appears on screen. When clicked, it opens a local file dialogue. Once the appropriate file is selected the dann data automatically uploads. The filename argument is not required for this version since the browser dialog takes care of it.

* varname <br/>
The name of the variable that holds the dann model.

* domID <br/>
The ID of the HTML element in which to place the `<input>` element. If left undefined, the `<input>` element is appended to the `<body>`.

* callback<br/>
A function to be called when the model finished loading.

ex:
```js
const nn = new Dann();
//opens a DOM file selector
nn.load('nn',undefined,function(err) {
    if (err) {
        console.log('Error loading the Dann model');
    } else {
        console.log('Successfully loaded the Dann model');
        nn.log();
    }
});
```

### load( name , callback );


##### Node version
Load a previously saved json file from ./savedDanns/. If the network's architechture is not the same, it is going to overwrite the Dann object.

* name<br/>
The name of the saved directory that holds the dann model.

* callback<br/>
A function to be called when the model finished loading.

ex:
```js
const nn = new Dann();
nn.load('savedname',function(err) {
    if (err) {
        console.log('Error loading the Dann model');
    } else {
        console.log('Successfully loaded the Dann model');
        nn.log();
    }
});
```

<br/>
