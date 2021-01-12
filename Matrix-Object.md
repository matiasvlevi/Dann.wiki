# Matrix Object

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
A matrix formatted as an array containing arrays.

<br/>

#### log( options );
Logs information about the matrix.


* options (optional) <br/>
Options on how to log the matrix.

<br/>

## Example

```js
const Matrix = require('dannjs').matrix;  //nodejs only

let m1 = new Matrix(3,3);

m1.log({table:true});
```
<br/><br/><br/>
