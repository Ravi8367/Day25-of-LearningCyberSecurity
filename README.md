# Day25-of-LearningCyberSecurity

# JavaScript

JavaScript is the Programming Language for the Web. JavaScript can update and change both HTML and CSS. JavaScript can calculate, manipulate and validate data.

# JavaScript Variables

There are 3 types of variables in JavaScript:

1.var

2.let

3.const

**JavaScript var:**

Variables declared with the var always have Global Scope.

Variables declared with the var keyword can NOT have block scope.

Variables declared with varinside a { } block can be accessed from outside the block:

{

  var x = 2;

}

x CAN be used here

**JavaScript Let:**

Variables declared with let have Block Scope

Variables declared with let must be Declared before use

Variables declared with let cannot be Redeclared in the same scope

Variables declared inside a { } block cannot be accessed from outside the block:

{
  
  let x = 2;

}

x can NOT be used here

**JavaScript Const:**

Variables defined with const cannot be Redeclared

Variables defined with const cannot be Reassigned

Variables defined with const have Block Scope

A variable defined with the const keyword cannot be reassigned:

Correct

const PI = 3.14159265359;

Incorrect

const PI;

PI = 3.14159265359;

