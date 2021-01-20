#### Import
```js
const Matrix = require('dannjs').matrix;
```
<br/>

#### Contructor( rows , cols )
When you create a matrix, you need to specify the number of rows & the number of columns.

```js
const m1 = new Matrix(4,4);
```

<br/>

### Object Properties

* rows <br/>
A numeric value representing the number of rows.
<br/>

* cols <br/>
A numeric value representing the number of columns.
<br/>

* matrix <br/>
The matrix as an array containing other arrays.
<br/>

## Functions

#### set( matrix );
This function sets the matrix of a matrix object.


* matrix <br/>
A matrix formatted as an array containing arrays. The initial dimensions don't need to be the same as the new matrix dimensions.

example:

```js

let m1 = new Matrix(3,3);

m1.log({table:true});
// outputs: 3x3 matrix

let matrix = [
    [1,0],
    [0,1]
];

m1.set(matrix);

m1.log({table:true});
// outputs: 2x2 matrix
```

<br/>

---

#### insert( value , x , y );
This function sets a specific value in the matrix.


* value <br/>
The value to be inserted into the specified coordinates in the matrix
<br/>

* x <br/>
Column index

<br/>

* y <br/>
Row index

<br/>


---
#### initiate( value );
This function resets the matrix, all values are set to the same value.

* value (optional)<br/>
The value to be set through out the matrix. Is set to  0 by default
<br/>


---

#### log( options );
Logs information about the matrix.


* options (optional) <br/>
Options on how to log the matrix.

| Property 	| Type 	| Function 	|
|:-:	|:-:	|-	|
| decimals 	| integer 	| The number of decimals the logged data is going to have. It is set to 3 by default. 	|
| Table 	| boolean 	| Whether or not we want to print our matrix in the form of a table or a normal Matrix object log. 	|

<br/>



<br/><br/><br/>
