# HAWK Language Reference Manual 

## 4. Expressions

The precedence of expression operations is the same as the order of the major subjections of this section. Within each subsection, operators have the same precedence. Left or right associativity will be specified in each of the subsections for each operator. 

### 4.1 Primary Expressions

Primary Expressions are identifiers, constants, (**do we have constants in our language?**) strings, or expressions in parentheses. 

*primary expressions*:

* *identifier*
* *constant*
* *string*
* *(expression)*

### 4.2 Pattern Expressions

** not 100% sure what this looks like...**

### 4.3 Postfix Expressions

Operators in postfix expressions group left to right.

*postfix-expression*:

* *postfix-expression[expression]*
* *postfix-expression(argument-expression-list)* //arglist is optional
* *postfix-expression++*
* *postfix-expression--*

#### 4.3.A Table References

A postfix expression followed by an expression in square brackets is a postfix expression denoting a subscripted table reference. The expression in square brackets must be a table key of type int or string, the postfix expression must be a table. **The whole expression is of type table, int, string, or double.**

#### 4.3.B Function Calls
A function call is a postfix expression (function designator) followed by parentheses containing a possibly empty, comma-separated list of assignment expressions which constitute the arguments to the function. **What type is a function?** A declaration for the function must previously exist in scope. 

The term *argument* refers to an expression passed by a function call, the term *parameter* refers to an input object or its identifier received by the function definition. 

**call by value, call by reference? do we make a copy of each argument?**

**can functions be called recursively?**

**can we declare functions without defining them?**

#### 4.3.C Postfix Incrementation
A postfix expression followed by ++ or -- operator is a postfix expression. The value of the expression is the value of the operand. The expression before and after the operator is applied has to be of type int. The operand is either incremented ++ or decremented -- by 1. 

**do we want postfix expressions**

**unrelated, but boolean values?**

### 4.4 Unary Operators

Expressions with unary operators group right to left.

*unary expression*:

* ++*unary expression*
* --*unary expression*
* *unary-operator cast-expression*

*unary-operator: -*

#### 4.4.A Prefix Incrementation 

A unary expression following a ++ or -- operator is a unary expression. The value of the expression is the value of the operand incremented ++ or decremented -- by 1. The expression before and after the operator is applied has to be of type int.

#### 4.4.B Unary Minus Operator 

The operand of the unary - operator must be of type int or double, and the result is the negative of its operand. An integral operand undergoes integral promotion. The type of the result is the type of the promoted operand. 

**signed types?**

### 4.5 Casts

A unary expression preceded by the parenthesized name of a type causes conversion of the value of the expression to the named type.

*cast-expression*:

* (type-name) cast-expression 

**the type of casts allowed are described in **

**functions provided for casts are**

**are we going to support this...? we have functions**

### 4.6 Multiplicative Operators

The multiplicative operators \*, /, and % group left-to-right.

*multiplicative-expression*:

* *multiplicative-expression \* cast-expression*
* *multiplicative-expression / cast-expression*
* *multiplicative-expression % cast-expression*

**are we supporting modulus**

The operands of \*, /, and % must be of type integer or double. The usual arithmetic conversions are performed on the operands.

The binary * operator denotes multiplication.

The binary / operator yields the quotient, and the % operator the remainder, of the division of the first operand by the second; if the second operand is 0, the result is undefined. Otherwise, it
is always true that (a/b)*b + a%b is equal to a. If both operands are non-negative, then the remainder is non-negative and smaller than the divisor, if not, it is guaranteed only that the absolute value of the remainder is smaller than the absolute value of the divisor. 

### 4.7 Additive Operators

The additive operators + and - group left-to-right. If the operands have type int or double, the usual arithmetic conversions are performed. 

** are we supporting string concatenation with +?**

*additive-expression:*

* *multiplicative-expression*
* *additive-expression + multiplicative-expression*
* *additive-expression - multiplicative-expression*

The result of the + operator is the sum of the operands. For strings, the sum is defined as the concatenation of the two strings.

### 4.8 Relational Operators

The relational operators group left-to-right. a<b<c is parsed as(a<b)<c, and evaluates to either 0 or 1.

**do we have boolean values? does it evaluate to 0 or 1 or T/F?**

*relational-expression:*

* *shift-expression*
* *relational-expression < shift-expression*
* *relational-expression > shift-expression*
* *relational-expression <= shift-expression*
* *relational-expression >= shift-expression*

The operators < (less), > (greater), <= (less or equal) and >= (greater or equal) all yield 0 if the specified relation is false and 1 if it is true. The type of the result is int. The usual arithmetic conversions are performed on arithmetic operands. 

**can we compare strings with > < >= =<?**

### 4.9 Equality Operators

*equality-expression:*

* *relational-expression*
* *equality-expression == relational-expression*
* *equality-expression != relational-expression*

The == (equal to) and the != (not equal to) operators are analogous to the relational operators except for their lower precedence. (Thus a<b == c<d is 1 whenever a<b and c<d have the
same truth-value.) 

** can we use these on strings?**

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



### 4.12 Conditional Operators

** I removed it. Just do a for loop, don't think we need the ternary '?' operator**


### 4.13 Assignment Expressions

There are several assignment operators; all group right-to-left.

*assignment-expression:*

* *conditional-expression*
* *unary-expression assignment-operator assignment-expression*
* *assignment-operator:*
	* one of = *= /= %= += -=

All require a modifiable lvalue as left operand. 

The type of an assignment expression is that of its left
operand, and the value is the value stored in the left operand after the assignment has taken place.

In the simple assignment with =, the value of the expression replaces that of the object referred to by the lvalue. If both operands have type int/double, the right operand is converted to the type of the left by the assignment

An expression of the form E1 op= E2 is equivalent to E1 = E1 op (E2) except that E1 is evaluated only once. 

### 4.14 Comma Operator

*expression:*

* *assignment-expression*
* *expression , assignment-expression*

A pair of expressions separated by a comma is evaluated left-to-right. The type and value of the result are the type and value of the right operand. 

All side effects from the evaluation of the left-operand are completed before beginning the evaluation of the right operand.

In contexts where comma is given a special meaning, for example in lists of function arguments and lists of initializers, the required syntactic unit is an assignment expression, so the comma operator appears only in a parenthetical grouping, for example,
 f(a, (t=3, t+2), c) has three arguments, the second of which has the value 5. 

### 4.15 Constant Expressions

**do we need?**










