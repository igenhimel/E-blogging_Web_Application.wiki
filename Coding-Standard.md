# Coding Standard:  NodeJS

## Variable Name:
Variable names with a single word will be lower case. For multiple words, the name will be Camel Casing. <br>

Example: <br>

<pre>int  section
int courseCode</pre>

## Boolean Variable
Boolean type, variable name will start with is, has or have.Is,has or have will follow the Camel Casing style. General naming conventions also work for Boolean data types. <br>

Example:<br>
<pre>isWinter = true
flag = false</pre>


## Methods Name:
Method names with a single word will be lower case. For names with multiple words, naming convention will be Camel Casing.<br>

Example:<br>
<pre>function toCelsius(fahrenheit) {
    return (5 / 9) * (fahrenheit - 32);
}</pre>

## Module Name:
Module names with a single word will be lower case. For names with multiple words, the naming convention will be Camel Casing.<br>

Example:<br>
<pre>module.export = getMyName(req, res){
    let myData = User.findOne({req.user.id})
    console.log(myData)
}</pre>

## Package Name:
Package names with a single word will be lower case. For names with multiple words, the naming convention will be Pascal Casing.<br>


## Class Name:
Class name will be a single word with First letter capital.<br>

Example:<br>
<pre>class Rectangle {
    constructor(height, width) {
    this.height = height;
    this.width = width;
   }
 }</pre>

## Formatting:

## Indentation:
We will use 1 tab or 4 spaces per indentation level. <br>

Example:<br>
<pre>function sum(a, b){
    return a + b
}</pre>
