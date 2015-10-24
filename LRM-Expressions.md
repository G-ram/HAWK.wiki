# HAWK Language Reference Manual 

## 4. Expressions

The precedence of expression operations is the same as the order of the major subjections of this section. Within each subsection, operators have the same precedence. Left or right associativity will be specified in each of the subsections for each operator. 

### 4.1 Primary Expressions

Primary Expressions are identifiers, constants, strings, or expressions in parentheses. 

*primary expressions*:

* *identifier*
* *constant*
* *string*
* *(expression)*

### 4.2 Postfix Expressions

Operators in postfix expressions group left to right.

*postfix-expression*:

* *postfix-expression[expression]*
* *postfix-expression(argument-expression-list)* //arglist is optional

#### 4.2.A Table References

A postfix expression followed by an expression in square brackets is a postfix expression denoting a subscripted table reference. The expression in square brackets must be a table key of type int or string, the postfix expression must be a table. The whole expression is of type table, int, string, or double (the value of the value associated with the key).

#### 4.2.B Function Calls
A function call is a postfix expression (function designator) followed by parentheses containing a possibly empty, comma-separated list of assignment expressions which constitute the arguments to the function. A declaration for the function must previously exist in scope. 

The term *argument* refers to an expression passed by a function call, the term *parameter* refers to an input object or its identifier received by the function definition. 

### 4.3 Unary Operators

Expressions with unary operators group right to left.

*unary expression*:

* *unary-operator cast-expression*

*unary-operator: -*

#### 4.3.A Unary Minus Operator 

The operand of the unary - operator must be of type int or double, and the result is the negative of its operand. An integral operand undergoes integral promotion. The type of the result is the type of the promoted operand. 

### 4.6 Multiplicative Operators

The multiplicative operators \*, /, and % group left-to-right.

*multiplicative-expression*:

* *multiplicative-expression \* cast-expression*
* *multiplicative-expression / cast-expression*
* *multiplicative-expression % cast-expression*

The operands of \*, /, and % must be of type integer or double. The usual arithmetic conversions are performed on the operands.

The binary * operator denotes multiplication.

The binary / operator yields the quotient, and the % operator the remainder, of the division of the first operand by the second; if the second operand is 0, the result is undefined. Otherwise, it
is always true that (a/b)*b + a%b is equal to a. If both operands are non-negative, then the remainder is non-negative and smaller than the divisor, if not, it is guaranteed only that the absolute value of the remainder is smaller than the absolute value of the divisor. 

### 4.7 Additive Operators

The additive operators + and - group left-to-right. If the operands have type int or double, the usual arithmetic conversions are performed. 

*additive-expression:*

* *multiplicative-expression*
* *additive-expression + multiplicative-expression*
* *additive-expression - multiplicative-expression*

The result of the + operator is the sum of the operands. For strings, the sum is defined as the concatenation of the two strings.

### 4.8 Relational Operators

The relational operators group left-to-right. a<b<c is parsed as(a<b)<c, and evaluates to either 0 or 1.

*relational-expression:*

* *shift-expression*
* *relational-expression < shift-expression*
* *relational-expression > shift-expression*
* *relational-expression <= shift-expression*
* *relational-expression >= shift-expression*

The operators < (less), > (greater), <= (less or equal) and >= (greater or equal) all yield 0 if the specified relation is false and 1 if it is true. The type of the result is int. The usual arithmetic conversions are performed on arithmetic operands. 

### 4.9 Equality Operators

*equality-expression:*

* *relational-expression*
* *equality-expression == relational-expression*
* *equality-expression != relational-expression*

The == (equal to) and the != (not equal to) operators are analogous to the relational operators except for their lower precedence. (Thus a<b == c<d is 1 whenever a<b and c<d have the
same truth-value.) 

### 4.10 Logical AND Operators

*logical-AND-expression:*

* *inclusive-OR-expression*
* *logical-AND-expression && inclusive-OR-expression*

The && operator groups left-to-right. It returns 1 if both its operands compare unequal to zero, 0 otherwise. 

&& guarantees left-to-right evaluation: the first operand is evaluated, including all side effects; if it is equal to 0, the value of the expression is 0. Otherwise, the right operand is evaluated, and if it is equal to 0, the expression's value is 0, otherwise 1.

The operands must be of type int or double, but don't have to be of the same type.
The result is int.

### 4.11 Logical OR Operators

*logical-OR-expression:*

* *logical-AND-expression* 
* *logical-OR-expression || logical-AND-expression*

The || operator groups left-to-right. It returns 1 if either of its operands compare unequal to zero, and 0 otherwise. 

|| guarantees left-to-right evaluation: the first operand is
evaluated, including all side effects; if it is unequal to 0, the value of the expression is 1. Otherwise, the right operand is evaluated, and if it is unequal to 0, the expression's value is 1, otherwise 0.

The operands must be of type int or double, but don't have to be of the same type.
The result is int. 

### 4.12 Constant Expressions

A constant expression is an expression that is just a constant. The type of the constant expression is the type of the constant, the value of the constant expression is the value of the constant.









