# Alk Reference Manual

<div id="toc_container">

*   [1 Introduction](#1-introduction)
    *   [1.1 Language motivation](#11-language-motivation)
    *   [1.2 Configuration Principle](#12-configuration-principle)
*   [2 Language](#2-language)
    *   [2.1 Keywords](#21-keywords)
    *   [2.2 Preprocessing](#22-preprocessing)
    *   [2.3 Expressions](#23-expressions)
        *   [2.3.1 Data type values](#231-data-type-values)
            *   [2.3.1a Simple data type values](#231a-simple-data-type-values)
                *   [2.3.1a.1 Integer](#231a1-integer)
                *   [2.3.1a.2 Float](#231a2-float)
                *   [2.3.1a.3 Bool](#231a3-bool)
                *   [2.3.1a.4 String](#231a4-string)
            *   [2.3.1b Compound data type values](#231b-compound-data-type-values)
                *   [2.3.1b.1 Array](#231b1-array)
                *   [2.3.1b.2 List](#231b2-list)
                *   [2.3.1b.3 Set](#231b3-set)
                *   [2.3.1b.4 Structure](#231b4-structure)
        *   [2.3.2 Data type operators](#232-data-type-operators)
            *   [2.3.2.1 Unary](#2321-unary)
            *   [2.3.2.2 Increment/Decrement](#2322-incrementdecrement)
            *   [2.3.2.3 Arithmetic](#2323-arithmetic)
            *   [2.3.2.4 Bitwise](#2324-bitwise)
            *   [2.3.2.5 Setwise](#2325-setwise)
            *   [2.3.2.6 Relational](#2326-relational)
            *   [2.3.2.7 Inclusive](#2327-inclusive)
            *   [2.3.2.8 Logical](#2328-logical)
            *   [2.3.2.9 Conditional](#2329-conditional)
        *   [2.3.3 Builtin Functions](#233-builtin-functions)
            *   [2.3.3.1 Mathematical](#2331-mathematical)
            *   [2.3.3.2 Conversion](#2332-conversion)
            *   [2.3.3.3 String based](#2333-string-based)
            *   [2.3.3.4 IO](#2334-io)
            *   [2.3.3.5 Probabilistic](#2335-probabilistic)
            *   [2.3.3.6 Structural](#2336-structural)
        *   [2.3.4 Builtin Methods](#234-builtin-methods)
            *   [2.3.4.1 Query](#2341-query)
            *   [2.3.4.2 Update](#2342-update)
    *   [2.4 Declarations and Initializations](#24-declarations-and-initializations)
        *   [2.4.1 Default initialization values](#241-default-initialization-values)
        *   [2.4.2 Dynamic allocation](#242-dynamic-allocation)
        *   [2.4.3 Iterable data types definition](#243-iterable-data-types-definition)
            *   [2.4.3.1 Expression based definition](#2431-expression-based-definition)
            *   [2.4.3.2 Interval based definition](#2432-interval-based-definition)
            *   [2.4.3.3 Filter specification based definition](#2433-filter-specification-based-definition)
            *   [2.4.3.4 Map specification based definition](#2434-map-specification-based-definition)
            *   [2.4.3.5 Empty definition](#2435-empty-definition)
    *   [2.5 Functions](#25-functions)
        *   [2.5.1 Function declaration](#251-function-declaration)
        *   [2.5.2 Function call](#252-function-call)
        *   [2.5.3 Return call](#253-return-call)
    *   [2.6 Instructions](#26-instructions)
        *   [2.6.1 Simple intructions](#261-simple-instructions)
            *   [2.6.1.1 Assignment](#2611-assignment)
            *   [2.6.1.2 Function Call](#2612-function-call)
            *   [2.6.1.3 Method Call](#2613-method-call)
            *   [2.6.1.4 Increment/Decrement](#2614-incrementdecrement)
        *   [2.6.2 Compound instructions](#262-compound-instructions)
        *   [2.6.3 Conditional instruction - if/else](#263-conditional-instruction---ifelse)
        *   [2.6.4 Repetitve instructions](#264-repetitive-instructions)
            *   [2.6.4.1 While instruction](#2641-while-instruction)
            *   [2.6.4.2 Do while instruction](#2642-do-while-instruction)
            *   [2.6.4.3 Repeat until instruction](#2643-repeat-until-intruction)
            *   [2.6.4.4 For instruction](#2644-for-instruction)
            *   [2.6.4.5 Foreach instruction](#2645-foreach-instruction)
            *   [2.6.4.6 Break and continue instructions](#2646-break-and-continue-instruction)
        *   [2.6.5 Nondeterministic instructions](#265-nondeterministic-instructions)
            *   [2.6.5.1 Choose/s.t. instruction](#2651-choosesuch-that-instruction)
            *   [2.6.5.2 Success and failure instructions](#2652-success-and-failure-instructions)
        *   [2.6.6 Probabilistic instructions](#266-probabilistic-instructions)
            *   [2.6.6.1 Random builtin function](#2661-random-builtin-function)
            *   [2.6.6.2 Uniform instruction](#2662-uniform-instruction)
*   [3 Options](#3-options)
    *   [3.1 Setting the algorithm to be run](#31-setting-the-algorithm-to-be-run)
    *   [3.2 Setting the initial configuration](#32-setting-the-initial-configuration)
    *   [3.3 Setting the precision](#33-setting-the-precision)
    *   [3.4 Show the metadata](#34-show-the-metadata)
    *   [3.5 Increase maximum allocation size](#35-increase-maximum-allocation-size)
    *   [3.6 Trigger exhaustive execution](#36-trigger-exhaustive-execution)
    *   [3.7 Help and version](#37-help-and-version)

</div>

<section id="introduction">

# 1 Introduction

<section id="introduction_1">

## 1.1 Language motivation

Alk is a programming language developed by the Alk Language Community, mainly formed by developers and professors of Faculty of Computer Science, University "Alexandru Ioan Cuza" University, Iasi. It firstly came out as an educational tool in 2016, meant to be used by the freshmen in order to develop and run specific algorithms.  
Its main purpose is to deliver a system easy to use and platform-independent, as its main user target is the students. Due to its educational reasons, Alk should display as many theoretical principles as possible in a light-weighted environment: no heavy dependencies, allow a flexible syntax and intuitive semantics.</section>

<section id="introduction_2">

## 1.2 Configuration principle

A configuration refers to a set of mappings between ids and values. Semantically, this represents an environment state at a given moment. Its main usage is related to Alk's input configuration and eventually the final metadata. Note than a configuration can have more than one such mapping. In case multiple mappings are defined, they should be space separated. It is recommended to keep these cells on separate lines where possible to increase visibility.  

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`var-name |-> value`</td>

</tr>

<tr>

<td>`var-name1 |-> value1  
var-name2 |-> value2`</td>

</tr>

</tbody>

</table>

**Var-name:**  
This refers to the variable name to which the given value will be assigned.  
**Value:**  
The value can be represented in any way. When an initial configuration is used, the Alk interpreter will parse the value as it does inside a normal Alk algorithm, which means that any kind of representation can be used (for example the interval or specification representations for an iterable data type value).  
Alk allows the initialization of the environment through an input configuration, which can be specified by using the [input option (-i)](#option-i). Also, if the [metadata option (-m)](#option-m) is used, the final configuration will be printed.

**Examples:**

*   Configuration with only one component: `a |-> 5`
*   Configuration with multiple components: `a |-> 5 b |-> 6.5 c |-> "abc" d |-> true e |-> [1, 2, 3] f |-> <1, 2, 3> g |-> {1, 2, 3} h |-> {x -> 1 y -> 2}`
*   Configuration making use of the Alk interpreter for parsing complex representations: `a |-> [2 * x | x from [1..10]]`

</section>

</section>

<section id="language">

# 2 Language

<section id="keywords">

## 2.1 Keywords

Below there is a table of all the keywords which can be interpreted. Alongside, there is a short description containing links to the topics which exploit those keywords.

<table border="1">

<tbody>

<tr>

<th>Keyword</th>

<th>Description</th>

</tr>

<tr>

<td>`break`</td>

<td>Part of the [break statement](#break-continue)</td>

</tr>

<tr>

<td>`choose`</td>

<td>Part of the [choose statement](#choose-instruction)</td>

</tr>

<tr>

<td>`continue`</td>

<td>Part of the [continue statement](#break-continue)</td>

</tr>

<tr>

<td>`do`</td>

<td>Part of the [do-while statement](#do-while-intruction)</td>

</tr>

<tr>

<td>`else`</td>

<td>Part of the [conditional statement](#conditional-instruction)</td>

</tr>

<tr>

<td>`emptyList`</td>

<td>Used to defined empty [list](#list)</td>

</tr>

<tr>

<td>`emptySet`</td>

<td>Used to defined empty [set](#set)</td>

</tr>

<tr>

<td>`for`</td>

<td>Part of the [for statement](#for-instruction)</td>

</tr>

<tr>

<td>`foreach`</td>

<td>Part of the [foreach statement](#foreach-instruction)</td>

</tr>

<tr>

<td>`from`</td>

<td>Used to represent [specifications](#iterable-data-types)</td>

</tr>

<tr>

<td>`failure`</td>

<td>Part of the [failure statement](#success-failure)</td>

</tr>

<tr>

<td>`if`</td>

<td>Part of the [conditional statement](#conditional-instruction)</td>

</tr>

<tr>

<td>`in`</td>

<td>Used as [inclusive operator](#inclusive-operator)</td>

</tr>

<tr>

<td>`include`</td>

<td>Part of the [include directive](#preprocessing)</td>

</tr>

<tr>

<td>`modifies`</td>

<td>Used to represent [global references inside functions](#functions)</td>

</tr>

<tr>

<td>`out`</td>

<td>Used to represent [output parameters](#functions)</td>

</tr>

<tr>

<td>`repeat`</td>

<td>Part of the [repeat-until statement](#repeat-until)</td>

</tr>

<tr>

<td>`return`</td>

<td>Part of the [return statement](#return-call)</td>

</tr>

<tr>

<td>`s.t.`</td>

<td>Part of the [choose statement](#choose-instruction)</td>

</tr>

<tr>

<td>`success`</td>

<td>Part of the [success statement](#success-failure)</td>

</tr>

<tr>

<td>`uniform`</td>

<td>Part of the [uniform statement](#uniform-instruction)</td>

</tr>

<tr>

<td>`until`</td>

<td>Part of the [repeat-until statement](#repeat-until)</td>

</tr>

<tr>

<td>`while`</td>

<td>Part of the [while statement](#while-instruction)</td>

</tr>

<tr>

<td>`xor`</td>

<td>Used as [xor operator](#bitwise-operator)</td>

</tr>

</tbody>

</table>

</section>

<section id="preprocessing">

## 2.2 Preprocessing

The preprocessing is a stage before the visiting one, which handles the directives. The only directive supported now is the include directive which allows the user to attach an external file into the current code-base. These directives are processed recursively, so the final generated program should have no include node. In case a cycle is detected, the Alk interpreter will report this and abort the execution.  

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`#include "file-path"`</td>

</tr>

</tbody>

</table>

**File-path:**  
The file path should point to a file which should be included in this current code. The inclusion will be done where the directive is used. In fact, this directive will be automatically replaced with the content of the file specified. The path can be absolute or relative. If the relative path is used, the origin is the file which includes it, not the initial file which is used in the -a option.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial file</th>

<th>Secondary file (`side.alk`)</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`#include "side.alk"  
b = a + 2;`</td>

<td>`a = 5;`</td>

<td>`a |-> 5  
b |-> 7`</td>

</tr>

<tr>

<td>`a = 9;  
#include "side.alk"  
b = a + 2;`</td>

<td>`a++;`</td>

<td>`a |-> 10  
b |-> 12`</td>

</tr>

<tr>

<td>`a = 9;  
b = a + 2;  
#include "side.alk"`</td>

<td>`a++;`</td>

<td>`a |-> 10  
b |-> 11`</td>

</tr>

</tbody>

</table>

</section>

<section id="expressions">

## 2.3 Expressions

<section id="data-types">

### 2.3.1 Data type values

<section id="simple-types">

#### 2.3.1a Simple data type values

<section id="integer">

##### 2.3.1a.1 Integer

The integer data type is a numeric type which allows storing data in form of integer numbers. There is no fixed bound for the dimension of one integer, as it is backed by an unlimited data structure designed for numeric usage. The complexity of the operations is dependent upon the size of the integer, thus not all computations should be considered to be working in constant time.  
To represent an integer, one should just simply write it in the decimal base, as this is the only way Alk can interpret it. For negative integers, the [unary operator](#unary-operator) `-` should be used in the representation.  

**Examples:**

*   Integer: `123456789`
*   Integer with a large number of digits: `1234567891011121314151617181920`
*   Integer with minus sign: `-123`
*   Zero integer: `0`

</section>

<section id="float">

##### 2.3.1a.2 Float

The float data type is a numeric type which allows storing data in form of numbers with floating point. There is no fixed bound for the dimension of the integer part, while the fractional part is limited by a _precision_ constant. By default, the precision is set to 10 decimals after the floating point and rounded after a _HALF_EVEN_ strategy. However this can be changed at the command line using the [precision option](#option-p). The complexity of the operations is dependent upon the size of the float, thus not all computations should be considered to be working in constant time.  
To represent a float, one should write it in the decimal base using a floating point which separates the integer part from the fractional part. These two parts should not be empty. The fractional part shouldn't necessarily respect the precision, it will be automatically trimmed. For negative floats, the [unary operator](#unary-operator) `-` should be used in the representation.  

**Examples:**

*   Float: `1234.098765`
*   Float with a large number of digits and decimals: `123456789.201918171615141312111`
*   Float with minus sign: `-123.456`
*   Float with 0 integer part: `0.123`
*   Float with 0 fractional part: `123.0`
*   Zero float: `0.0`

</section>

<section id="bool">

##### 2.3.1a.3 Bool

The bool data type is a logical type which allows storing data in form of logical primitives. Therefore, a bool can have one out of the two possible values: `true` or `false`. The complexity of the operations with such types should be considered constant.  
To represent a bool, one should write it using the `true` or `false` keywords.  

**Examples:**

*   True bool: `true`
*   False bool: `false`

</section>

<section id="string">

##### 2.3.1a.4 String

The string data type is a character type which allows storing data in form of character strings. There is no fixed bound for the length of the string and can be used as a single character representation when its size is one, or the empty string when its size is zero. The complexity of the operations is dependent upon the size of the string, thus not all computations should be considered to be working in constant time.  
To represent a string, one should enclose a character sequence in double quotes. For the empty string, provide an empty sequence inside the double quotes pair.  

**Examples:**

*   String: `"abcxyz"`
*   String also containing non-alphanumerical characters: `"a1%x]\0 and &p./?"`
*   String of size 1 (representation of a single character): `"a"`
*   Empty string: `""`

</section>

</section>

<section id="compound-types">

#### 2.3.1b Compound data type values

<section id="array">

##### 2.3.1b.1 Array

An array is a heterogeneous compound data type which can store multiple values in a sequential way with contiguous allocation. The array is limited in size by a _MAX_SIZE_ constant which is initially set to one billion. This can be however altered by the [size option](#option-z) providing another maximum. The array is [dynamically allocated](#dynamic-allocation), so there is no need to initialize the array beforehand.  
The types of values contained in one array can be both simple or compound. Also, it doesn't have a limit in the nesting depth, so one can enclose a unlimited number of values inside the array. The complexities are either linear or constant, depending on the operations.  
To represent an array, one should choose out of the four possible ways to define an iterable data type. The canonical representation is the expression based one, as is the most comprehensive.  

**Examples:**

*   [Expression based representation](#expression-representation): `[1, "abc", true, 0.5, [1..5], < "a", "b" >, {0.5, 0.6}, {x -> 2 y -> 3}]`
*   [Interval based representation](#interval-representation): `[1..5]`
*   [Filter specification](#filter-representation): `[x from [1..5] | x % 2 == 1]`
*   [Map specification](#map-representation): `[2 * x | x from [1..5]]`
*   Empty array: `[]`

</section>

<section id="list">

##### 2.3.1b.2 List

A list is a heterogeneous compound data type which can store multiple values in a sequential way with discontinuous allocation. The list is limited in size by a _MAX_SIZE_ constant which is initially set to one billion. This can be however altered by the [size option](#option-z) providing another maximum.  
The types of values contained in one list can be both simple or compound. Also, it doesn't have a limit in the nesting depth, so one can enclose a unlimited number of values inside the list. The complexities are either linear or constant, depending on the operations.  
To represent a list, one should choose out of the four possible ways to define an iterable data type. The canonical representation is the expression based one, as is the most comprehensive. In order to represent the empty list, use the `emptyList` keyword, or the simple _open/close_ syntax.  

**Examples:**

*   [Expression based representation](#expression-representation): `< 1, "abc", true, 0.5, [1..5], < "a", "b" >, {0.5, 0.6}, {x -> 2 y -> 3} >`
*   [Interval based representation](#interval-representation): `< 1..5 >`
*   [Filter specification](#filter-representation): `< x from [1..5] | x % 2 == 1 >`
*   [Map specification](#map-representation): `< 2 * x | x from [1..5] >`
*   Empty list: `emptyList`
*   Empty list with _open/close_ syntax: `< >`

</section>

<section id="set">

##### 2.3.1b.3 Set

A set is a heterogeneous compound data type which can store multiple unique values in a non-sequential way with discontinuous allocation. The set is limited in size by a _MAX_SIZE_ constant which is initially set to one billion. This can be however altered by the [size option](#option-z) providing another maximum.  
The types of values contained in one set can be both simple or compound. Also, it doesn't have a limit in the nesting depth, so one can enclose a unlimited number of values inside the set. The complexities are either linear or constant, depending on the operations.  
To represent a set, one should choose out of the four possible ways to define an iterable data type. The canonical representation is the expression based one, as is the most comprehensive. In order to represent the empty set, use the `emptySet` keyword, or the simple _open/close_ syntax.  

**Examples:**

*   [Expression based representation](#expression-representation): `{1, "abc", true, 0.5, [1..5], < "a", "b" >, {0.5, 0.6}, {x -> 2 y -> 3}}`
*   [Interval based representation](#interval-representation): `{1..5}`
*   [Filter specification](#filter-representation): `{x from [1..5] | x % 2 == 1}`
*   [Map specification](#map-representation): `{2 * x | x from [1..5]}`
*   Empty set: `emptySet`
*   Empty set with _open/close_ syntax: `{}`

</section>

<section id="structure">

##### 2.3.1b.4 Structure

A structure is a heterogeneous compound data type which can store multiple values based on a unique identifier. The structure is limited in size by a _MAX_SIZE_ constant which is initially set to one billion. This can be however altered by the [size option](#option-z) providing another maximum. The structure is [dynamically allocated](#dynamic-allocation), so there is no need to initialize the structure beforehand.  
The types of values contained in one structure can be both simple or compound. Also, it doesn't have a limit in the nesting depth, so one can enclose a unlimited number of values inside the structure.  
To represent a structure, one should enclose in curly braces a sequence of space separated _pair components_ which are of form `key -> value`. An empty structure can't be defined, so it should contain at least one component.  

**Examples:**

*   Simple structure with two components: `{x -> 2 y -> 5}`
*   Complex structure: `{a -> 0.5 b -> [1, 2, 3, 4, 5] c -> < "a", "b" > d -> {0.5, 0.6} e -> {x -> 2 y -> 3} x -> 1 y -> "abc" z -> true}`

</section>

</section>

</section>

<section id="operators">

### 2.3.2 Data type operators

The majority of the operators are C-like. However there are new sets of operators meant to simplify the operations between certain data types (setwise operators, inclusive operators). In this section, each operator will be explained in terms of behavior, data types and the result of the evaluation. Below it is a table meant to illustrate the priority of operators inside an expression.  
In the table, if the number in the priority column is lower, then the operator will be executed quicker. For example, the conditional operator will be evaluated at the end. The ones which share the same priority, are executed in the order they appear in the expression. In order to suppress this order of evaluation, one can use the round parenthesis (for example: `(2 + 3) * 4` will result in `20`).  
To eliminate the confusion, in case of multiple `++` or `--` signs, they are parsed from left to right, which means that in an expression like `2+++3`, the evaluation will consider that there is a postfix operator and a plus sign: `(2++) + 3`. In case of `+++2`, there is a prefix operator and a unary plus sign: `++(+2)`.

<table border="1">

<tbody>

<tr>

<th>Priority</th>

<th>Operator set</th>

<th>Operators</th>

</tr>

<tr>

<td>1</td>

<td>Unary</td>

<td>`[], .`</td>

</tr>

<tr>

<td>2</td>

<td>Increment / Decrement</td>

<td>`++ (post), -- (post)`</td>

</tr>

<tr>

<td>3</td>

<td>Unary</td>

<td>`+ (unary), - (unary), !`</td>

</tr>

<tr>

<td>4</td>

<td>Increment / Decrement</td>

<td>`++ (pre), -- (pre)`</td>

</tr>

<tr>

<td>5</td>

<td>Arithmetic</td>

<td>`*, /, %`</td>

</tr>

<tr>

<td>6</td>

<td>Arithmetic</td>

<td>`+, -`</td>

</tr>

<tr>

<td>7</td>

<td>Bitwise</td>

<td>`<<, >>`</td>

</tr>

<tr>

<td>8</td>

<td>Bitwise</td>

<td>`&`</td>

</tr>

<tr>

<td>9</td>

<td>Bitwise</td>

<td>`|, xor`</td>

</tr>

<tr>

<td>10</td>

<td>Setwise</td>

<td>`U, ^, \`</td>

</tr>

<tr>

<td>11</td>

<td>Relational</td>

<td>`<, >, <=, >=`</td>

</tr>

<tr>

<td>12</td>

<td>Relational</td>

<td>`==, !=`</td>

</tr>

<tr>

<td>13</td>

<td>Inclusive</td>

<td>`in`</td>

</tr>

<tr>

<td>14</td>

<td>Logical</td>

<td>`&&`</td>

</tr>

<tr>

<td>15</td>

<td>Logical</td>

<td>`||`</td>

</tr>

<tr>

<td>16</td>

<td>Conditional</td>

<td>`?:`</td>

</tr>

</tbody>

</table>

<section id="unary-operator">

#### 2.3.2.1 Unary

Some unary operators are used in order to suggest the mathematical representations of positive and negative numeric values. Other operators are used for data access (over arrays or structures). The complexity of these operations is constant. The table below explains the behavior of the unary operators when the values _a_ and _x_ are used. Note that in the example below we consider _id_ as a literal identifier.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Positive</td>

<td>`+a`</td>

<td>Keeps the sign of _a_</td>

</tr>

<tr>

<td>Negative</td>

<td>`-a`</td>

<td>Changes the sign of _a_</td>

</tr>

<tr>

<td>Not</td>

<td>`!a`</td>

<td>Changes the truth value of the bool value _a_</td>

</tr>

<tr>

<td>Bracket</td>

<td>`a[x]`</td>

<td>Access the xth element of _a_</td>

</tr>

<tr>

<td>Dot</td>

<td>`a.id`</td>

<td>Access the element stored under the _id_ identifier inside _a_</td>

</tr>

</tbody>

</table>

Depending on the operator used and the types of the operands, there can be several return types described in the table below:

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Data type 1</th>

<th>Data type 2</th>

<th>Return type</th>

</tr>

<tr>

<td>Positive</td>

<td>integer</td>

<td></td>

<td>integer</td>

</tr>

<tr>

<td>Positive</td>

<td>float</td>

<td></td>

<td>float</td>

</tr>

<tr>

<td>Negative</td>

<td>integer</td>

<td></td>

<td>integer</td>

</tr>

<tr>

<td>Negative</td>

<td>float</td>

<td></td>

<td>float</td>

</tr>

<tr>

<td>Not</td>

<td>boolean</td>

<td></td>

<td>boolean</td>

</tr>

<tr>

<td>Bracket</td>

<td>array</td>

<td>integer greater or equal to 0 and less than the size of the array</td>

<td>data type of the element on the xth position</td>

</tr>

<tr>

<td>Dot</td>

<td>structure</td>

<td></td>

<td>data type of the element stored at the specified identifier</td>

</tr>

</tbody>

</table>

**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>Positive</th>

<th>Negative</th>

<th>Not</th>

<th>Bracket</th>

<th>Dot</th>

</tr>

<tr>

<td>Integer</td>

<td>`+(-2) is -2`</td>

<td>`-(-2) is 2`</td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Float</td>

<td>`-(+2.2) is -2.2`</td>

<td>`+(+2.2) is 2.2`</td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Bool</td>

<td></td>

<td></td>

<td>`!true is false`</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Array</td>

<td></td>

<td></td>

<td></td>

<td>`[1, 2, 3][2] is 3`</td>

<td></td>

</tr>

<tr>

<td>Structure</td>

<td></td>

<td></td>

<td></td>

<td></td>

<td>`{x -> 2 y -> 3}.x is 2`</td>

</tr>

</tbody>

</table>

</section>

<section id="id-operator">

#### 2.3.2.2 Increment/Decrement

There are four types of operators to easily increment or decrement a numeric value. The complexity of these operators is constant. The table below explains the behavior of the operators when a numeric value _a_ is used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Postfix increment</td>

<td>`a++`</td>

<td>Increases the value of _a_ by 1, but the old value is used in the current expression</td>

</tr>

<tr>

<td>Postfix decrement</td>

<td>`a--`</td>

<td>Decreseas the value of _a_ by 1, but the old value is used in the current expression</td>

</tr>

<tr>

<td>Prefix increment</td>

<td>`++a`</td>

<td>Increases the value of _a_ by 1 and the new value is used in the current expression</td>

</tr>

<tr>

<td>Prefix decrement</td>

<td>`--a`</td>

<td>Decreases the value of _a_ by 1 and the new value is used in the current expression</td>

</tr>

</tbody>

</table>

There is a difference between a postfix and prefix operator:

*   The prefix operator changes the value of the operand and the expression continues to work with the updated value.
*   The postfix operator changes the value of the operand, but the expression continues to work with its old value.

Note that only numeric values are valid for this kind of operations. Also, the result always has the same type as the initial value.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>Postfix increment</th>

<th>Postfix decrement</th>

<th>Prefix increment</th>

<th>Prefix decrement</th>

</tr>

<tr>

<td>Integer</td>

<td>`3++ is 3`</td>

<td>`3-- is 3`</td>

<td>`++3 is 4`</td>

<td>`--3 is 2`</td>

</tr>

<tr>

<td>Float</td>

<td>`3.2++ is 3.2`</td>

<td>`3.2-- is 3.2`</td>

<td>`++3.2 is 4.2`</td>

<td>`--3.2 is 2.2`</td>

</tr>

</tbody>

</table>

</section>

<section id="artihmetic-operator">

#### 2.3.2.3 Arithmetic

There are two subcategories of arithmetic operators: additive (+, -) and multiplicative (*, /, %). The complexity of those operators are theoretically constant. However, the size of the numbers can matter, so the real complexity is in fact `O(N + M)` for additive operators, and `O(N * M)` for the multiplicative operators, where `N` and `M` are the number of digits in the operands.  
The table below explains the behavior of the operators when two numeric values _a_ and _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Addition</td>

<td>`a + b`</td>

<td>Computes the sum of _a_ and _b_</td>

</tr>

<tr>

<td>Subtraction</td>

<td>`a - b`</td>

<td>Computes the difference between _a_ and _b_</td>

</tr>

<tr>

<td>Multiplication</td>

<td>`a * b`</td>

<td>Computes the product of _a_ and _b_</td>

</tr>

<tr>

<td>Division</td>

<td>`a / b`</td>

<td>Computes the division's result of _a_ and _b_</td>

</tr>

<tr>

<td>Mod operator</td>

<td>`a % b`</td>

<td>Computes the remainder left over when _a_ is divided by _b_</td>

</tr>

</tbody>

</table>

The string data type also has an implementation for the addition operator. The complexity of such operation is `O(N) + O(M)`, where `N` and `M` are the lengths of the string operands. The table below explains the behavior of the additive operator when two strings _a_ and _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Concatenation</td>

<td>`a + b`</td>

<td>Computes a string representing the concatenation of _a_ and _b_</td>

</tr>

</tbody>

</table>

The results of these first operators are numeric, but the exact resulted data type is sometimes dependent upon the operands. It means that it is relevant what data types _a_ and _b_ have: either integer or float. The table below illustrates of what data type the result is depending on the operator and operands. To be noted than an error is thrown when the mod operator works with a float operand.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Result data type</th>

<th>Operands data types</th>

</tr>

<tr>

<td>Concatenation</td>

<td>string</td>

<td>string, string</td>

</tr>

<tr>

<td>Addition / Subtraction / Multiplication</td>

<td>integer</td>

<td>integer, integer</td>

</tr>

<tr>

<td>Addition / Subtraction / Multiplication</td>

<td>float</td>

<td>float, integer / integer, float / float, float</td>

</tr>

<tr>

<td>Division</td>

<td>float</td>

<td>integer, integer / float, integer / integer, float / float, float</td>

</tr>

<tr>

<td>Mod operator</td>

<td>integer</td>

<td>integer, integer</td>

</tr>

</tbody>

</table>

**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type 1</th>

<th>Data type 2</th>

<th>Addition / Concatenation</th>

<th>Subtraction</th>

<th>Multiplication</th>

<th>Division</th>

<th>Mod operator</th>

</tr>

<tr>

<td>Integer</td>

<td>Integer</td>

<td>`3 + 2 is 5`</td>

<td>`3 - 2 is 1`</td>

<td>`3 * 2 is 6`</td>

<td>`3 / 2 is 1`</td>

<td>`3 % 2 is 1`</td>

</tr>

<tr>

<td>Integer</td>

<td>Float</td>

<td>`3 + 2.2 is 5.2`</td>

<td>`3 - 2.2 is 0.8`</td>

<td>`3 * 2.2 is 6.6`</td>

<td>`3 / 2.2 is 1.3636363636`</td>

<td></td>

</tr>

<tr>

<td>Float</td>

<td>Integer</td>

<td>`3.2 + 2 is 5.2`</td>

<td>`3.2 - 2 is 1.2`</td>

<td>`3.2 * 2 is 6.4`</td>

<td>`3.2 / 2 is 1.6`</td>

<td></td>

</tr>

<tr>

<td>Float</td>

<td>Float</td>

<td>`3.2 + 2.2 is 5.4`</td>

<td>`3.2 - 2.2 is 1.0`</td>

<td>`3.2 * 2.2 is 7.04`</td>

<td>`3.2 / 2.2 is 1.4545454545`</td>

<td></td>

</tr>

<tr>

<td>String</td>

<td>String</td>

<td>`"abc" + "xyz" is "abcxyz"`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

</section>

<section id="bitwise-operator">

#### 2.3.2.4 Bitwise

There are five types of operators which work on the bits of integer values. The complexity of these operators is theoretically constant. However, it can be severely influenced by the size of the numbers used. Therefore we can assume that the real complexity is in fact `max(log(N), log(M))`, where `N` and `M` are the operands. The table below explains the behavior of the operators when the integer values _a_ and _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Bitwise and</td>

<td>`a & b`</td>

<td>Computes the result of a bitwise and operation between _a_ and _b_</td>

</tr>

<tr>

<td>Bitwise or</td>

<td>`a | b`</td>

<td>Computes the result of a bitwise or operation between _a_ and _b_</td>

</tr>

<tr>

<td>Bitwise xor</td>

<td>`a xor b`</td>

<td>Computes the result of an bitwise xor operation between _a_ and _b_</td>

</tr>

<tr>

<td>Left shift</td>

<td>`a << b`</td>

<td>Computes the result after a bit shift of _a_ with _b_ bits to the left</td>

</tr>

<tr>

<td>Right shift</td>

<td>`a >> b`</td>

<td>Computes the result after a bit shift of _a_ with _b_ bits to the right</td>

</tr>

</tbody>

</table>

Note that only integer operands are valid for this kind of operations. Also, the result of these operations is always integer.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type 1</th>

<th>Data type 2</th>

<th>Bitwise and</th>

<th>Bitwise or</th>

<th>Bitwise xor</th>

<th>Left shift</th>

<th>Right shift</th>

</tr>

<tr>

<td>Integer</td>

<td>Integer</td>

<td>`12 & 10 is 8`</td>

<td>`12 | 10 is 14`</td>

<td>`12 xor 10 is 6`</td>

<td>`12 << 10 is 12288`</td>

<td>`12 >> 2 is 3`</td>

</tr>

</tbody>

</table>

</section>

<section id="setwise-operator">

#### 2.3.2.5 Setwise

There are three types of operators which work exclusively on sets and represent the mathematical set operators. The complexity of these operators is linear, so we can consider the complexity class `O(max(|A|, |B|))`, where `A` and `B` are the set operands. The table below explains the behavior of the operators when the set values _a_ and _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Union</td>

<td>`a U b`</td>

<td>Computes the union of the represented sets by _a_ and _b_</td>

</tr>

<tr>

<td>Intersection</td>

<td>`a ^ b`</td>

<td>Computes the intersection of the represented sets by _a_ and _b_</td>

</tr>

<tr>

<td>Difference</td>

<td>`a \ b`</td>

<td>Computes the difference of the represented sets by _a_ and _b_</td>

</tr>

</tbody>

</table>

Note that the result of these operators is always a set and the operands should be evaluated to set.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type 1</th>

<th>Data type 2</th>

<th>Union</th>

<th>Intersection</th>

<th>Difference</th>

</tr>

<tr>

<td>Set</td>

<td>Set</td>

<td>`{1, 2, 3} U {2, 3, 4} is {1, 2, 3, 4}`</td>

<td>`{1, 2, 3} ^ {2, 3, 4} is {2, 3}`</td>

<td>`{1, 2, 3} \ {2, 3, 4} is {1}`</td>

</tr>

</tbody>

</table>

</section>

<section id="relational-operator">

#### 2.3.2.6 Relational

There are two subcategories of relational operators: equality (==, !=) and comparing (<, <=, >=, >).  
There are six types of operators which work on multiple type of values in order to evaluate relational expressions. The complexity of these operators is linear over the size of the operands. For some simple data types, the complexity is `O(max(N, M))` where `N` and `M` are the number of digits in the numeric operands or the length of the string operands. In case of bool types, the complexity is linear. For compound structures, the complexity is the same, but it multiplies with the complexity of checking for the equality of each member. The table below explains the behavior of the operators when the values _a_ and _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Equal</td>

<td>`a == b`</td>

<td>Checks if _a_ and _b_ have equal values</td>

</tr>

<tr>

<td>Not equal</td>

<td>`a != b`</td>

<td>Checks if _a_ and _b_ don't have equal values</td>

</tr>

<tr>

<td>Lower than</td>

<td>`a < b`</td>

<td>Checks if _a_ has a value lower than _b_</td>

</tr>

<tr>

<td>Lower than or equal</td>

<td>`a <= b`</td>

<td>Checks if _a_ has a value lower than _b_ or if _a_ and _b_ have equal values</td>

</tr>

<tr>

<td>Greater than or equal</td>

<td>`a >= b`</td>

<td>Checks if _a_ has a value greater than _b_ or if _a_ and _b_ have equal values</td>

</tr>

<tr>

<td>Greater than</td>

<td>`a > b`</td>

<td>Checks if _a_ has a value greater than _b_</td>

</tr>

</tbody>

</table>

These kind of operations have different meanings depending on the data types used for the operands. However, the result is always consistent in data type; these operators always deliver a bool result. The table below describes how these checks are made for each kind of data type.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Result data type</th>

<th>Operands data types</th>

<th>Description</th>

</tr>

<tr>

<td>Equality: ==, !=</td>

<td>bool</td>

<td>integer, integer / float, integer / integer, float / float, float</td>

<td>Check if the represented numeric values are equal or not</td>

</tr>

<tr>

<td>Comparing: <, <=, =>, ></td>

<td>bool</td>

<td>integer, integer / float, integer / integer, float / float, float</td>

<td>Check the relation between the represented numeric values</td>

</tr>

<tr>

<td>Equality: ==, !=</td>

<td>bool</td>

<td>string, string</td>

<td>Check if the represented character strings are the same or not</td>

</tr>

<tr>

<td>Comparing: <, <=, =>, ></td>

<td>bool</td>

<td>string, string</td>

<td>Check the lexicographical relation between the represented character strings</td>

</tr>

<tr>

<td>Equality: ==, !=</td>

<td>bool</td>

<td>bool, bool</td>

<td>Check if both bool have the same truth value or not</td>

</tr>

<tr>

<td>Equality: ==, !=</td>

<td>bool</td>

<td>array, array</td>

<td>Check if both arrays have the same size. In case they do, check each pair of elements from same positions in the two arrays to detect if they are equal or not.</td>

</tr>

<tr>

<td>Equality: ==, !=</td>

<td>bool</td>

<td>list, list</td>

<td>Check if both lists have the same size. In case they do, check each pair of elements from same positions in the two lists to detect if they are equal or not.</td>

</tr>

<tr>

<td>Equality: ==, !=</td>

<td>bool</td>

<td>set, set</td>

<td>Check if both sets have the same size. In case they do, check that both coincide with their intersection or not.</td>

</tr>

<tr>

<td>Equality: ==, !=</td>

<td>bool</td>

<td>structure, structure</td>

<td>Check if both structures have the same set of identifiers. In case they do, check if the values associated with each identifier in the structures are equal or not.</td>

</tr>

</tbody>

</table>

**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type 1</th>

<th>Data type 2</th>

<th>Equal</th>

<th>Not equal</th>

<th>Lower than</th>

<th>Lower than or equal</th>

<th>Greater than or equal</th>

<th>Greater than</th>

</tr>

<tr>

<td>Integer</td>

<td>Integer</td>

<td>`1 == 5 is false`</td>

<td>`1 != 5 is true`</td>

<td>`1 < 5 is true`</td>

<td>`1 <= 5 is true`</td>

<td>`1 >= 5 is false`</td>

<td>`1 > 5 is false`</td>

</tr>

<tr>

<td>Integer</td>

<td>Float</td>

<td>`1 == 1.0 is true`</td>

<td>`1 != 1.0 is false`</td>

<td>`1 < 1.0 is false`</td>

<td>`1 <= 1.0 is true`</td>

<td>`1 >= 1.0 is true`</td>

<td>`1 > 1.0 is false`</td>

</tr>

<tr>

<td>Float</td>

<td>Integer</td>

<td>`1.2 == 1 is false`</td>

<td>`1.2 != 1 is true`</td>

<td>`1.2 < 1 is false`</td>

<td>`1.2 <= 1 is false`</td>

<td>`1.2 >= 1 is true`</td>

<td>`1.2 > 1 is true`</td>

</tr>

<tr>

<td>Float</td>

<td>Float</td>

<td>`1.2 == 1.3 is false`</td>

<td>`1.2 != 1.3 is true`</td>

<td>`1.2 < 1.3 is true`</td>

<td>`1.2 <= 1.3 is true`</td>

<td>`1.2 >= 1.3 is false`</td>

<td>`1.2 > 1.3 is false`</td>

</tr>

<tr>

<td>String</td>

<td>String</td>

<td>`"abc" == "xyz" is false`</td>

<td>`"abc" != "xyz" is true`</td>

<td>`"abc" < "xyz" is true`</td>

<td>`"abc" <= "xyz" is true`</td>

<td>`"abc" >= "xyz" is false`</td>

<td>`"abc" > "xyz" is false`</td>

</tr>

<tr>

<td>Bool</td>

<td>Bool</td>

<td>`true == false is false`</td>

<td>`true != false is true`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Array</td>

<td>Array</td>

<td>`[1, "abc"] == [1, "abc"] is true`</td>

<td>`[1, "abc"] != [1, "abc"] is false`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>List</td>

<td>List</td>

<td>`<1, "abc"> == <1.1, "abc"> is false`</td>

<td>`<1, "abc"> != <1.1, "abc"> is true`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Set</td>

<td>Set</td>

<td>`{1, "abc"} == {1, "abc"} is true`</td>

<td>`{1, "abc"} != {1, "abc"} is false`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Structure</td>

<td>Structure</td>

<td>`{x->1.1 y->"abc"} == {x->"abc" y->1.1} is false`</td>

<td>`{x->1.1 y->"abc"} != {x->"abc" y->1.1} is true`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

</section>

<section id="inclusive-operator">

#### 2.3.2.7 Inclusive

The inclusive operator is used in order to detect if a specific element is contained by an iterable data type. The complexity is linear as each element in the iterable structure is checked against the probe, so we can consider `O(N * X)`, where `N` is the size of the structure and `X` is the complexity to test equality. The table below explains the behavior of the inclusive operator when the value _a_ and iterable value _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Inclusive</td>

<td>`a in b`</td>

<td>Checks if _a_ is contained in _b_ or not.</td>

</tr>

</tbody>

</table>

Note that the inclusive operator always returns a bool value. Also, _b_ should always evaluate to an iterable data type. In order to check the inclusion, the equal operator is used.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type 1</th>

<th>In array</th>

<th>In list</th>

<th>In set</th>

</tr>

<tr>

<td>Integer</td>

<td>`2 in [1, 2, 3] is true`</td>

<td>`4 in <1, 2, 3> is false`</td>

<td>`4 in {1, 2, 3} is false`</td>

</tr>

<tr>

<td>Float</td>

<td>`2.2 in [1, 2, 3] is false`</td>

<td>`2.0 in <1, 2, 3> is true`</td>

<td>`2.0 in {1, 2, 3} is true`</td>

</tr>

<tr>

<td>Bool</td>

<td>`true in [false] is false`</td>

<td>`true in < true, false > is true`</td>

<td>`true in {true, false} is true`</td>

</tr>

<tr>

<td>String</td>

<td>`"abc" in ["abc", "xyz"] is true`</td>

<td>`"abc" in <"Abc", "xyz"> is false`</td>

<td>`"abc" in {"Abc", "xyz"} is false`</td>

</tr>

<tr>

<td>Array</td>

<td>`[1, 2] in [1, [1, 2.2], 3] is false`</td>

<td>`[1, 2] in <1, [1, 2.0], 3> is true`</td>

<td>`[1, 2] in {1, [1, 2], 3} is true`</td>

</tr>

<tr>

<td>List</td>

<td>`<1, 2> in [1, <1, 2.2>, 3] is false`</td>

<td>`<1, 2> in <1, <1, 2.0>, 3> is true`</td>

<td>`<1, 2> in {1, <1, 2>, 3} is true`</td>

</tr>

<tr>

<td>Set</td>

<td>`{1, 2} in [1, {1, 2.2}, 3] is false`</td>

<td>`{1, 2} in <1, {1, 2.0}, 3> is true`</td>

<td>`{1, 2} in {1, {1, 2}, 3} is true`</td>

</tr>

<tr>

<td>Structure</td>

<td>`{x->2 y->3} in [1, {x->2.2 y->3}, 3] is false`</td>

<td>`{x->2 y->3} in <1, {x->2.0 y->3}, 3> is true`</td>

<td>`{x->2 y->3} in {1, {x->2 y->3}, 3} is true`</td>

</tr>

</tbody>

</table>

</section>

<section id="logical-operator">

#### 2.3.2.8 Logical

There are three types of operators which work on the bool values in order to evaluate logical expressions. The complexity for these operands is constant. The table below explains the behavior of the operators when the bool values _a_ and _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Logical and</td>

<td>`a && b`</td>

<td>Computes the result of a logical and operation between _a_ and _b_</td>

</tr>

<tr>

<td>Logical or</td>

<td>`a || b`</td>

<td>Computes the result of a logical or operation between _a_ and _b_</td>

</tr>

</tbody>

</table>

Note that only bool values are valid for this kind of operations. Also, the result of these operations is always bool.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type 1</th>

<th>Data type 2</th>

<th>Logical and</th>

<th>Logical or</th>

</tr>

<tr>

<td>Bool</td>

<td>Bool</td>

<td>`true && false is false`</td>

<td>`true || false is true`</td>

</tr>

</tbody>

</table>

</section>

<section id="conditional-operator">

#### 2.3.2.9 Conditional

The conditional operator is used as an inline conditional statement and is the only ternary operator by now. The complexity for this operator is constant. The table below explains the behavior of the operator when the bool value _a_ and other values _b_ and _c_ are used.

<table border="1">

<tbody>

<tr>

<th>Operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Conditional</td>

<td>`a ? b : c`</td>

<td>Evaluates to _b_ only if _a_ is true, otherwise it evaluates to _c_</td>

</tr>

</tbody>

</table>

Note that _a_ should always evaluate to a bool value, while there is no restriction over the data types of _b_ and _c_. The result is either _b_ or _c_.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type 1</th>

<th>Data type 2</th>

<th>Data type 3</th>

<th>Conditional</th>

</tr>

<tr>

<td>Bool</td>

<td>Integer</td>

<td>String</td>

<td>`true ? 5 : "abc" is 5`</td>

</tr>

<tr>

<td>Bool</td>

<td>Float</td>

<td>Bool</td>

<td>`false ? 2.5 : true is true`</td>

</tr>

<tr>

<td>Bool</td>

<td>Array</td>

<td>List</td>

<td>`true ? [1, 2, 3] : <4, 5, 6> is [1, 2, 3]`</td>

</tr>

<tr>

<td>Bool</td>

<td>Set</td>

<td>Structure</td>

<td>`false ? {1, 2, 3} : {x->2 y->3} is {x->2 y->3}`</td>

</tr>

</tbody>

</table>

</section>

</section>

<section id="builtin-functions">

### 2.3.3 Builtin Functions

The builtin functions have the highest priority as long as they can be seen as predicates. An important aspect is that there can't be custom defined functions with the same name as the builtin functions.

<section id="mathematical-functions">

#### 2.3.3.1 Mathematical

There are several mathematical builtin functions. All of them work with numeric types and also evaluate to numeric values. The table below explains the behavior of the mathematical builtin functions when the numeric values _a_ and _b_ are used.

<table border="1">

<tbody>

<tr>

<th>Builtin Function</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Sin</td>

<td>`sin(a)`</td>

<td>Returns the sine of _a_, where _a_ is a numeric value representing radian units</td>

</tr>

<tr>

<td>Cos</td>

<td>`cos(a)`</td>

<td>Returns the cosine of _a_, where _a_ is a numeric value representing radian units</td>

</tr>

<tr>

<td>Tan</td>

<td>`tan(a)`</td>

<td>Returns the tangent of _a_, where _a_ is a numeric value representing radian units</td>

</tr>

<tr>

<td>Asin</td>

<td>`asin(a)`</td>

<td>Returns the inverse sine of _a_, where _a_ is a numeric value which should be in _[-1, 1]_ interval</td>

</tr>

<tr>

<td>Acos</td>

<td>`acos(a)`</td>

<td>Returns the inverse cosine of _a_, where _a_ is a numeric value which should be in _[-1, 1]_ interval</td>

</tr>

<tr>

<td>Atan</td>

<td>`atan(a)`</td>

<td>Returns the inverse tangent of _a_, where _a_ is a numeric value which should be in _[-1, 1]_ interval</td>

</tr>

<tr>

<td>Log</td>

<td>`log(a)`</td>

<td>Returns the natural logarithm of _a_, where _a_ is a positive numeric value</td>

</tr>

<tr>

<td>Pow</td>

<td>`pow(a, b)`</td>

<td>Returns _a_ power _b_</td>

</tr>

<tr>

<td>Sqrt</td>

<td>`sqrt(a)`</td>

<td>Returns the square root of _a_</td>

</tr>

<tr>

<td>Pi</td>

<td>`pi()`</td>

<td>Returns the value of _π_</td>

</tr>

<tr>

<td>Abs</td>

<td>`abs(a)`</td>

<td>Returns the absolute value of _a_</td>

</tr>

</tbody>

</table>

Note that all the functions above are working with numeric type values: integer or float. The result of these functions are all float, no matter the operands' types. In the examples section we presume that the precision was set to 3 decimals after the floating point.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Operand 1</th>

<th>Operand 2</th>

<th>Sin</th>

<th>Cos</th>

<th>Tan</th>

<th>Asin</th>

<th>Acos</th>

<th>Atan</th>

<th>Log</th>

<th>Pow</th>

<th>Sqrt</th>

<th>Pi</th>

<th>Abs</th>

</tr>

<tr>

<td>Integer</td>

<td>Integer</td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td>`pow(2, 3) is 8.0`</td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Integer</td>

<td>Float</td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td>`pow(2, 3.2) is 11.313`</td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Float</td>

<td>Integer</td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td>`pow(2.5, 3) is 15.625`</td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Float</td>

<td>Float</td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td>`pow(2.5, 3.5) is 24.705`</td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>Integer</td>

<td></td>

<td>`sin(2) is 0.909`</td>

<td>`cos(2) is -0.412`</td>

<td>`tan(2) is -2.185`</td>

<td>`asin(1) is 1.570`</td>

<td>`acos(-1) is 3.141`</td>

<td>`atan(1) is 0.785`</td>

<td>`log(2) is 0.693`</td>

<td></td>

<td>`sqrt(2) is 1.414`</td>

<td></td>

<td>`abs(2) is 2.0`</td>

</tr>

<tr>

<td>Float</td>

<td></td>

<td>`sin(-2.5) is -0.598`</td>

<td>`cos(-2.5) is -0.801`</td>

<td>`tan(-2.5) is 0.747`</td>

<td>`asin(-0.5) is -0.523`</td>

<td>`acos(-0.5) is 2.094`</td>

<td>`atan(-0.5) is -0.463`</td>

<td>`log(0.5) is -0.693`</td>

<td></td>

<td>`sqrt(0.5) is 0.707`</td>

<td></td>

<td>`abs(-0.5) is 0.5`</td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td></td>

<td>`pi() is 3.141`</td>

<td></td>

</tr>

</tbody>

</table>

</section>

<section id="conversion-functions">

#### 2.3.3.2 Conversion

There are only two conversion builtin functions while are used in order to change the data type of one numerical value from float to integer or from integer to float. The table below explains the behavior of the conversion builtin functions when the numeric value _a_ is used.

<table border="1">

<tbody>

<tr>

<th>Builtin Function</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Int</td>

<td>`int(a)`</td>

<td>Converts the numeric value of _a_ to an integer representation.</td>

</tr>

<tr>

<td>Float</td>

<td>`float(a)`</td>

<td>Converts the numeric value of _a_ to a float representation.</td>

</tr>

</tbody>

</table>

Note that the int function can produce data loss if _a_ has a non-zero fractional part. Also, the only data type allowed for _a_ is either float or integer.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>Int</th>

<th>Float</th>

</tr>

<tr>

<td>Integer</td>

<td>`int(2) is 2`</td>

<td>`float(2) is 2.0`</td>

</tr>

<tr>

<td>Float</td>

<td>`int(2.5) is 2`</td>

<td>`float(2.5) is 2.5`</td>

</tr>

</tbody>

</table>

</section>

<section id="string-functions">

#### 2.3.3.3 String based

There is only one string based function which is used in order to determine the size of a string. The table below explains the behavior of the string based builtin function when the string value _a_ is used.

<table border="1">

<tbody>

<tr>

<th>Builtin Function</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Len</td>

<td>`len(a)`</td>

<td>Returns the size of the string _a_ in number of characters.</td>

</tr>

</tbody>

</table>

Note that the len builtin function returns a positive integer and the only valid operand data type is string.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>Len</th>

</tr>

<tr>

<td>String</td>

<td>`len("abc") is 3`</td>

</tr>

</tbody>

</table>

</section>

<section id="io-functions">

#### 2.3.3.4 IO

There is only one IO function which is used in order to print to the terminal a provided value. The table below explains the behavior of the IO builtin function when the value _a_ is used.

<table border="1">

<tbody>

<tr>

<th>Builtin Function</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Print</td>

<td>`print(a)`</td>

<td>Writes to the terminal a string which represents the value _a_</td>

</tr>

</tbody>

</table>

Note than any kind of value is valid for the print function as all data types do have a string representation. This can't be used inside an expression as it doesn't return any value. It can however be used as a standalone function call.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>Print</th>

</tr>

<tr>

<td>Integer</td>

<td>`print(2) prints 2`</td>

</tr>

<tr>

<td>Float</td>

<td>`print(2.5) prints 2.5`</td>

</tr>

<tr>

<td>Bool</td>

<td>`print(true) prints true`</td>

</tr>

<tr>

<td>String</td>

<td>`print("abc") prints true`</td>

</tr>

<tr>

<td>Array</td>

<td>`print([1, 2, 3]) prints [1, 2, 3]`</td>

</tr>

<tr>

<td>List</td>

<td>`print(< 1, 2, 3 >) prints < 1, 2, 3 >`</td>

</tr>

<tr>

<td>Set</td>

<td>`print({1, 2, 3}) prints {1, 2, 3}`</td>

</tr>

<tr>

<td>Structure</td>

<td>`print({x -> 2 y -> 5}) prints {x -> 2 y -> 5}`</td>

</tr>

</tbody>

</table>

</section>

<section id="probabilistic-functions">

#### 2.3.3.5 Probabilistic

There is only one probabilistic function which is used to randomly generate an integer value using an uniform distribution. The table below explains the behavior of the probabilistic builtin function when the integer value _a_ is used.

<table border="1">

<tbody>

<tr>

<th>Builtin Function</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Random</td>

<td>`random(a)`</td>

<td>Returns a random integer number which is strictly less than _a_ and greater than or equal to 0</td>

</tr>

</tbody>

</table>

Note than only integer values are valid for the operand. Also, the use of this function triggers an probabilistic execution.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>Print</th>

</tr>

<tr>

<td>Integer</td>

<td>`random(4) returns a value in {0, 1, 2, 3} with uniform probability`</td>

</tr>

</tbody>

</table>

</section>

<section id="structural-functions">

#### 2.3.3.6 Structural

There is only one structural function which is used to compute a set containing a single element. The table below explains the behavior of the structural builtin function when the value _a_ is used.

<table border="1">

<tbody>

<tr>

<th>Builtin Function</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>SingletonSet</td>

<td>`singletonSet(a)`</td>

<td>Returns a set containing a single element _a_</td>

</tr>

</tbody>

</table>

Note that this function always return a set and the operand data type is irrelevant. This can also be reproduced with a simpler syntax `{a}`, where a is the only element in the set.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>SingletonSet</th>

</tr>

<tr>

<td>Integer</td>

<td>`singletonSet(2) is {2}`</td>

</tr>

<tr>

<td>Float</td>

<td>`singletonSet(2.5) is {2.5}`</td>

</tr>

<tr>

<td>Bool</td>

<td>`singletonSet(true) is {true}`</td>

</tr>

<tr>

<td>String</td>

<td>`singletonSet("abc") is {"abc"}`</td>

</tr>

<tr>

<td>Array</td>

<td>`singletonSet([1, 2, 3]) is {[1, 2, 3]}`</td>

</tr>

<tr>

<td>List</td>

<td>`singletonSet(<1, 2, 3>) is {<1, 2, 3>}`</td>

</tr>

<tr>

<td>Set</td>

<td>`singletonSet({1, 2, 3}) is {{1, 2, 3}}`</td>

</tr>

<tr>

<td>Structure</td>

<td>`singletonSet({x -> 2 y -> 3}) is {{x -> 2 y -> 3}}`</td>

</tr>

</tbody>

</table>

</section>

</section>

<section id="builtin-methods">

### 2.3.4 Builtin Methods

The builtin methods have a high priority; in fact they have the same priority as the dot operator and the bracket operator. However, the order of these operators is relevant in execution. Also, the parenthesis can override these rules. In order to call a builtin method, there is a special syntax which should be used.

<table border="1">

<tbody>

<tr>

<th>Syntax for method-call</th>

</tr>

<tr>

<td>`reference.method-name(method-parameters)`</td>

</tr>

</tbody>

</table>

**Reference:**  
The reference usually has to point to a specific location which should be already created (the dynamic allocation doesn't activate in this scenario). The most basic type of reference is an identifier, which already exists or will be automatically created in the environment. A more complex reference is composed out of an identifier and a sequence of brackets and dot operators to indicate a specific location inside a compound data type value.  
**Method-name:**  
The methods are all builtin, meaning that the method-name should be chosen from a predefined list of names, depending upon the desired behavior. Custom methods are not supported at the moment.  
**Method-parameters:**  
The method-parameters component is a list of comma separated expressions. The number of expressions should match the number of parameters requested by the builtin method. Also, depending on the method, the evaluation data type values should match the parameters constraints (ex: `at` method works only with specific integers)  

<section id="query-builtin-methods">

#### 2.3.4.1 Query

There are several query methods which are used in order to get information about some values (strings or compound). They do not modify the value. The table below explains the behavior of the query builtin methods when the target value _a_, the integer value _x_ and the string value _y_ are used.

<table border="1">

<tbody>

<tr>

<th>Builtin Method</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>At</td>

<td>`a.at(x)`</td>

<td>Evaluates to the element on the xth position in the compound value _a_. _x_ should be greater than 0 and less than the size</td>

</tr>

<tr>

<td>Size</td>

<td>`a.size()`</td>

<td>Computes the size of _a_ in constant time</td>

</tr>

<tr>

<td>TopBack</td>

<td>`a.topBack()`</td>

<td>Evaluates to the last element in the value _a_</td>

</tr>

<tr>

<td>TopFront</td>

<td>`a.topFront()`</td>

<td>Evaluates to the first element in the value _a_</td>

</tr>

<tr>

<td>Split</td>

<td>`a.split()`</td>

<td>Returns an array of characters resulted after spliting the string _a_</td>

</tr>

<tr>

<td>Split with regex</td>

<td>`a.split(y)`</td>

<td>Returns an array of strings resulted after splitting the string _a_ with a regular expression _y_</td>

</tr>

</tbody>

</table>

Note that all these methods are returning different kind of data types (depending on the operand and method). Also, not all compound data types are eligible for all these methods. The table below illustrates these aspects.

<table border="1">

<tbody>

<tr>

<th>Builtin Method</th>

<th>Data type</th>

<th>Return</th>

<th>Return Type</th>

</tr>

<tr>

<td>At</td>

<td>string, array or list</td>

<td>the element on the xth position in the value</td>

<td>the data type of the element at the xth position</td>

</tr>

<tr>

<td>Size</td>

<td>array, list or set</td>

<td>the number of values nested in the value</td>

<td>integer</td>

</tr>

<tr>

<td>Size</td>

<td>string</td>

<td>the number of characters in the string</td>

<td>integer</td>

</tr>

<tr>

<td>TopBack</td>

<td>list</td>

<td>the last element in the value</td>

<td>the data type of the last element in the value</td>

</tr>

<tr>

<td>TopFront</td>

<td>list</td>

<td>the first element in the value</td>

<td>the data type of the first element in the value</td>

</tr>

<tr>

<td>TopFront</td>

<td>list</td>

<td>the first element in the value</td>

<td>the data type of the first element in the value</td>

</tr>

<tr>

<td>Split</td>

<td>string</td>

<td>the characters which can be found in the string</td>

<td>an array of characters</td>

</tr>

<tr>

<td>Split with regex</td>

<td>string</td>

<td>the strings resulted after splitting the string with a regex</td>

<td>an array of strings</td>

</tr>

</tbody>

</table>

For the at method, one should provide a valid integer value _x_.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Data type</th>

<th>At</th>

<th>Size</th>

<th>TopBack</th>

<th>TopFront</th>

<th>Split</th>

<th>Split with regex</th>

</tr>

<tr>

<td>String</td>

<td>`"abc".at(2) is "c"`</td>

<td>`"abc".size() is 3`</td>

<td></td>

<td></td>

<td>`"abc".split() is ["a", "b", "c"]`</td>

<td>`"a c".split(" ") is ["a", "c"]`</td>

</tr>

<tr>

<td>Array</td>

<td>`[5, 7, 10].at(1) is 7`</td>

<td>`[5, 7, 10].size() is 3`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>List</td>

<td>`<5, 7, 10>.at(1) is 7`</td>

<td>`<5, 7, 10>.size() is 3`</td>

<td>`<5, 7, 10>.topBack() is 10`</td>

<td>`<5, 7, 10>.topFront() is 6`</td>

<td></td>

<td></td>

</tr>

<tr>

<td>Set</td>

<td></td>

<td>`{5, 7, 10}.size() is 3`</td>

<td></td>

<td></td>

<td></td>

<td></td>

</tr>

</tbody>

</table>

</section>

<section id="update-builtin-methods">

#### 2.3.4.2 Update

There are several update methods which are used in order to modify some values (string or compound). They do modify the value and return a reference to the modified object. The table below explains the behavior of the query builtin methods when the target value _a_ and values _x_, _y_ are used.

<table border="1">

<tbody>

<tr>

<th>Builtin Method</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Non-Sequential Insert</td>

<td>`a.insert(x)`</td>

<td>Insert value _x_ into a non-sequential value _a_</td>

</tr>

<tr>

<td>Sequential Insert</td>

<td>`a.insert(x, y)`</td>

<td>Insert value _y_ into a sequential value _a_ at position _x_</td>

</tr>

<tr>

<td>PopBack</td>

<td>`a.popBack()`</td>

<td>Remove the last element in a sequential value _a_</td>

</tr>

<tr>

<td>PopFront</td>

<td>`a.popFront()`</td>

<td>Remove the first element in a sequential value _a_</td>

</tr>

<tr>

<td>PushBack</td>

<td>`a.pushBack(x)`</td>

<td>Add the value _x_ as the last element of a sequential value _a_</td>

</tr>

<tr>

<td>PushFront</td>

<td>`a.pushFront(x)`</td>

<td>Add the value _x_ as the first element of a sequential value _a_</td>

</tr>

<tr>

<td>Remove</td>

<td>`a.remove(x)`</td>

<td>Removes value _x_ from a non-sequential value _a_</td>

</tr>

<tr>

<td>RemoveAt</td>

<td>`a.removeAt(x)`</td>

<td>Removes the element at position _x_ from a sequential value _a_</td>

</tr>

<tr>

<td>RemoveAllEqTo</td>

<td>`a.removeAllEqTo(x)`</td>

<td>Removes all elements equal to _x_ from value _a_</td>

</tr>

<tr>

<td>Update</td>

<td>`a.update(x, y)`</td>

<td>Updates the value from position _x_ to value _y_ inside the sequential value _a_</td>

</tr>

</tbody>

</table>

Note that there is a distinction between the sequential (array, list) values and non-sequential values (set). Also, there are restrictions on the values of _x_ and _y_. All of these are described in the table below.

<table border="1">

<tbody>

<tr>

<th>Builtin Method</th>

<th>Data type</th>

<th>First parameter</th>

<th>Second parameter</th>

</tr>

<tr>

<td>Non-Sequential Insert</td>

<td>set</td>

<td>Any kind of value</td>

<td></td>

</tr>

<tr>

<td>Sequential Insert</td>

<td>array, list</td>

<td>An integer greater or equal to 0 and less or equal to the size of the target value</td>

<td>Any kind of value</td>

</tr>

<tr>

<td>PopBack</td>

<td>array, list</td>

<td></td>

<td></td>

</tr>

<tr>

<td>PopFront</td>

<td>array, list</td>

<td></td>

<td></td>

</tr>

<tr>

<td>PushBack</td>

<td>array, list</td>

<td>Any kind of value</td>

<td></td>

</tr>

<tr>

<td>PushFront</td>

<td>array, list</td>

<td>Any kind of value</td>

<td></td>

</tr>

<tr>

<td>Remove</td>

<td>set</td>

<td>Any kind of value</td>

<td></td>

</tr>

<tr>

<td>RemoveAt</td>

<td>array, list</td>

<td>An integer greater or equal to 0 and less than the size of the target value</td>

<td></td>

</tr>

<tr>

<td>RemoveAllEqTo</td>

<td>array, list</td>

<td>Any kind of value</td>

<td></td>

</tr>

<tr>

<td>Update</td>

<td>array, list</td>

<td>An integer greater or equal to 0 and less than the size of the target value</td>

<td>Any kind of value</td>

</tr>

</tbody>

</table>

Note that all these methods return the modified value (which is the same as the target value used). This means that multiple methods can be chained: `a.pushBack(x).popBack()` is a valid expression.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Method</th>

<th>Array</th>

<th>List</th>

<th>Set</th>

</tr>

<tr>

<td>Non-Sequential Insert</td>

<td></td>

<td></td>

<td>`{1, 2, 3}.insert(4) is {1, 2, 3, 4}`</td>

</tr>

<tr>

<td>Insert</td>

<td>`[1, 2, 3].insert(1, 4) is [1, 4, 2, 3]`</td>

<td>`<1, 2, 3>.insert(1, 4) is <1, 4, 2, 3>`</td>

<td></td>

</tr>

<tr>

<td>PopBack</td>

<td>`[1, 2, 3].popBack() is [1, 2]`</td>

<td>`<1, 2, 3>.popBack() is <1, 2>`</td>

<td></td>

</tr>

<tr>

<td>PopFront</td>

<td>`[1, 2, 3].popFront() is [2, 3]`</td>

<td>`<1, 2, 3>.popFront() is <2, 3>`</td>

<td></td>

</tr>

<tr>

<td>PushBack</td>

<td>`[1, 2, 3].pushBack(4) is [1, 2, 3, 4]`</td>

<td>`<1, 2, 3>.pushBack(4) is <1, 2, 3, 4>`</td>

<td></td>

</tr>

<tr>

<td>PushFront</td>

<td>`[1, 2, 3].pushFront(4) is [4, 1, 2, 3]`</td>

<td>`<1, 2, 3>.pushFront(4) is <4, 1, 2, 3>`</td>

<td></td>

</tr>

<tr>

<td>Remove</td>

<td></td>

<td></td>

<td>`{1, 2, 3}.remove(2) is {1, 3}`</td>

</tr>

<tr>

<td>RemoveAt</td>

<td>`[1, 2, 3].removeAt(1) is [1, 3]`</td>

<td>`<1, 2, 3>.removeAt(1) is <1, 3>`</td>

<td></td>

</tr>

<tr>

<td>RemoveAllEqTo</td>

<td>`[1, 2, 1].removeAllEqTo(1) is [2]`</td>

<td>`<1, 2, 1>.removeAllEqTo(1) is <2>`</td>

<td></td>

</tr>

<tr>

<td>Update</td>

<td>`[1, 2, 3].update(1, 4) is [1, 4, 3]`</td>

<td>`<1, 2, 3>.update(1, 4) is <1, 4, 3>`</td>

<td></td>

</tr>

</tbody>

</table>

</section>

</section>

</section>

<section id="declarations_initializations">

## 2.4 Declarations and Initializations

<section id="default-initialization">

### 2.4.1 Default initialization values

In the context of using Alk, the variables should not be declared, so there is no concept alike the default initialization. This is due to the fact that, Alk does not create pristine variables which do have a default value (or a garbage value). The variables created are in fact spawned because they are needed into an assign, so no intermediary value is used.  
However, there is a similar concept to the default values present in Alk. The idea of unknown value is used when dealing with non-returning functions inside expressions or empty spaces inside dynamically allocated arrays. The next section will show that this unknown value is.</section>

<section id="dynamic-allocation">

### 2.4.2 Dynamic allocation

There is an important feature of Alk regarding the allocation. Due to the fact that one wants to use uninitialized compound data values, Alk offers support for dynamically allocation arrays/structures such that the references used do make sense and point to a valid memory address.  
For this matter, imagine the following example: `a[2].x = 5;`. Note that this is the only instruction in the parsed algorithm. As variables should not be declared, this statement should work without any other specifications. For this job, Alk will automatically assign to the variable `a` an array data type value, which will have the size of 3, in order to allow the use of the bracket operator. Furthermore, at the index 2, a structure should be allocated in order to match the dot operator. Finally, after those two enclosed values were created, the assignment will work as Alk will automatically allocate a component with id `x` which will be assigned to 5. However, the process above has a practical flow: what happens to the extra allocated space? In the example above, what values will be assigned to `a[0]` and `a[1]`. For this matter, Alk uses a special kind of representation, the `?` character which will symbolize that the specified additional space is unusable in the current state. So any usage of `a[0]` or `a[1]` will result in an error. However, one can assign new values to these references in order to properly access them afterwards.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Assignment statement</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a[2][3].x.y[1].z = 2;`</td>

<td>`a |-> [?, ?, [?, ?, ?, {x -> {y -> [?, {z -> 2}]}}]]`</td>

</tr>

<tr>

<td>`a[0][1][2][3][4] = 2;`</td>

<td>`a |-> [[?, [?, ?, [?, ?, ?, [?, ?, ?, ?, 2]]]]]`</td>

</tr>

<tr>

<td>`a.x.y.z = 2;`</td>

<td>`a |-> {x -> {y -> {z -> 2}}}`</td>

</tr>

</tbody>

</table>

</section>

<section id="iterable-data-types">

### 2.4.3 Iterable data types definition

<section id="expression-representation">

#### 2.4.3.1 Expression based definition

The expression based definitions are the basic way to define one iterable data type value. It allows one to enclose between specific characters, a series of comma separated expressions. Each expression will be evaluated and the result will be considered to be contained by the specified data type in the order provided. Note that a set can change the order of the elements.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Representation</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a = [1+1, {1, 2, 3} U {2, 3, 4}, 1.2/2];`</td>

<td>`a |-> [2, {1, 2, 3, 4}, 0.6]`</td>

</tr>

<tr>

<td>`a = <1+1, {1, 2, 3} U {2, 3, 4}, 1.2/2>;`</td>

<td>`a |-> <2, {1, 2, 3, 4}, 0.6>`</td>

</tr>

<tr>

<td>`a = {1+1, {1, 2, 3} U {2, 3, 4}, 1.2/2};`</td>

<td>`a |-> {0.6, 2, {1, 2, 3, 4}}`</td>

</tr>

</tbody>

</table>

</section>

<section id="interval-representation">

#### 2.4.3.2 Interval based definition

The interval based definition provides a way to easily instantiate an iterable data type value with a sequence of integers contained in a specified interval. The order of the elements will be ascending.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Representation</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a = [1..5];`</td>

<td>`a |-> [1, 2, 3, 4, 5]`</td>

</tr>

<tr>

<td>`a = <1..5>;`</td>

<td>`a |-> <1, 2, 3, 4, 5>`</td>

</tr>

<tr>

<td>`a = {1..5};`</td>

<td>`a |-> {1, 2, 3, 4, 5}`</td>

</tr>

</tbody>

</table>

</section>

<section id="filter-representation">

#### 2.4.3.3 Filter specification based definition

This type of representation is well suited in scenarios in which one wants to apply a certain filtering over the elements of a container. The filtering specification has a boolean expression provided which will be run using each element in a source value in order to detect if the chosen element shall pass the filtering or not. This depends on the result of the boolean expression.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Representation</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a = [x from [1..5] | x % 2 == 0];`</td>

<td>`a |-> [2, 4]`</td>

</tr>

<tr>

<td>`a = < x from [1..5] | x % 2 == 1 >;`</td>

<td>`a |-> <1, 3, 5>`</td>

</tr>

<tr>

<td>`a = {x from [1..5] | x % 2 == 0};`</td>

<td>`a |-> {2, 4}`</td>

</tr>

</tbody>

</table>

</section>

<section id="map-representation">

#### 2.4.3.4 Map specification based definition

This type of representation is well suited in scenarios in which one wants to apply a certain mapping function over all elements in a source value. The mapping process has an expression whose resulting values will be contained inside the final value.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Representation</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a = [2 * x | x from [1..5]];`</td>

<td>`a |-> [2, 4, 6, 8, 10]`</td>

</tr>

<tr>

<td>`a = <2 * x | x from [1..5]>;`</td>

<td>`a |-> <2, 4, 6, 8, 10>`</td>

</tr>

<tr>

<td>`a = {2 * x | x from [1..5]};`</td>

<td>`a |-> {2, 4, 6, 8, 10}`</td>

</tr>

</tbody>

</table>

</section>

<section id="empty-representation">

#### 2.4.3.5 Empty definition

There are several ways to instantiate an empty iterable data type value. Note that for some of those there are special keywords which automatically evaluated to an empty specified compound value.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Representation</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a = [];`</td>

<td>`a |-> []`</td>

</tr>

<tr>

<td>`a = < >;`</td>

<td>`a |-> < >`</td>

</tr>

<tr>

<td>`a = {};`</td>

<td>`a |-> {}`</td>

</tr>

<tr>

<td>`a = emptyList;`</td>

<td>`a |-> < >`</td>

</tr>

<tr>

<td>`a = emptySet;`</td>

<td>`a |-> {}`</td>

</tr>

</tbody>

</table>

</section>

</section>

<section id="functions">

## 2.5 Functions

<section id="function-declaration">

### 2.5.1 Function declaration

Functions can be declared anywhere inside the algorithm and their score is global. This is due to the fact that function declarations are statements, so they can be used inside any sequence of statements. Note that it is recommended to declare the functions to the global scope anyway.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`function-name(param-list) modifies global-list`</td>

</tr>

<tr>

<td>`function-name(param-list)`</td>

</tr>

<tr>

<td>`function-name()`</td>

</tr>

<tr>

<td>`function-name() modifies global-list`</td>

</tr>

</tbody>

</table>

**Function-name:**  
The function name should be an id after which the function will be identified and eventually be called.  
**Param-list:**  
The parameters list is a component which should be replaced with a list of comma separated parameters. These can belong to a set of two types: input and output parameters. The input parameters can be changed, but the modifications won't be reflected in the calling state (so this parameters are in fact copies of the arguments used). The output parameters reference however the values provided at the function call, so any modification over these values will be made on the argument values as well. In order to mark which are the output parameters and which are not, the following syntax is used:

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

<th>Meaning</th>

</tr>

<tr>

<td>`param-name`</td>

<td>input parameter</td>

</tr>

<tr>

<td>`out param-name`</td>

<td>Output parameter</td>

</tr>

</tbody>

</table>

The param-name component should be an id with which the value given will be referenced. Note that functions open separate environments, so any variable used here should not affect the ones in the outer scope - so the same id can be used for different values.  
**Global-list:**  
The list which is after the modifies keyword is a list of variables from the global scope which can be changed by this function. This syntax is used in order to allow the reuse of some ids which were initially used in the global scope. Note that all the parameters which come after the modifies keyword are output parameters, so any change on those will reflect in the global scope.  
**Examples:**  

<table border="1">

<tbody>

<tr>

<th>Algorithm</th>

<th>Output</th>

</tr>

<tr>

<td>`func(a, b, c)  
{  
   c = a + b;  
   print(c);  
}  
a = 2;  
b = 3;  
c = 4;  
func(a, b, c);  
print(c);`</td>

<td>`5  
4`</td>

</tr>

<tr>

<td>`func(a, b, out c)  
{  
   c = a + b;  
   print(c);  
}  
a = 2;  
b = 3;  
c = 4;  
func(a, b, c);  
print(c);`</td>

<td>`5  
5`</td>

</tr>

<tr>

<td>`func(a, b) modifies c  
{  
   c = a + b;  
   print(c);  
}  
a = 2;  
b = 3;  
c = 4;  
func(a, b);  
print(c);`</td>

<td>`5  
5`</td>

</tr>

<tr>

<td>`func(a, b)  
{  
   c = a + b;  
   print(c);  
}  
a = 2;  
b = 3;  
c = 4;  
func(a, b);  
print(c);`</td>

<td>`5  
4`</td>

</tr>

</tbody>

</table>

</section>

<section id="function-call-stmt">

### 2.5.2 Function call

The function call is the main way to trigger the code inside a declared function. Note that a function can be called only after it was defined. The number of parameters should match, and the modifies list should have only ids of variables which are already in the global environment. Also, an important fact is that the output parameters can't take expressions or static values as argument. Therefore, the argument for an output parameter can be only an id (a reference).  
A function call can be used inside a single function call statement. This kind of function should not necessarily return, as the returning value will be lost. The other use case is function calls inside expressions. For this scenario, the functions should return, otherwise an error will be shown.  
There are already examples of function calls inside single statements in the previous section. Function calls inside expressions are shown in the next section.</section>

<section id="return-call">

### 2.5.3 Return call

In order to make a function return a value, the return statement should be used. This will take a computed value and return it to the calling context. Note that the execution of the function is halted at this point, so no other statement after the return will execute.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`return;`</td>

</tr>

<tr>

<td>`return expression;`</td>

</tr>

</tbody>

</table>

Note that there can be no return value. In this case, the return call is used only to trigger the stopping of the function. If a value is used however, the value will be propagated to the calling context.  
**Expression:**  
The expression component should evaluate to a valid value which is meant to be sent to the calling context.  
**Examples:**  

<table border="1">

<tbody>

<tr>

<th>Algorithm</th>

<th>Output</th>

</tr>

<tr>

<td>`func(a, b)  
{  
   return a + b;  
}  
a = 2;  
b = 3;  
print(func(a, b));`</td>

<td>`5`</td>

</tr>

<tr>

<td>`func() modifies a  
{  
   return 2 * a;  
}  
a = 2;  
a += func() * 2;  
print(a);`</td>

<td>`10`</td>

</tr>

<tr>

<td>`func(out a, out b)  
{  
   a = 2  
   return ;  
   b = 2;  
}  
a = 5;  
b = 5;  
func(a, b);  
print(a);  
print(b);`</td>

<td>`2  
5`</td>

</tr>

</tbody>

</table>

</section>

</section>

<section id="instructions">

## 2.6 Instructions

<section id="simple-instructions">

### 2.6.1 Simple instructions

<section id="assignment">

#### 2.6.1.1 Assignment

The assignment statement is a way to directly assign a specific value to a reference. The value can be of any kind as the variable can change types at the runtime according to [dynamic typing](#dynamic-allocation). The reference can be a simple identifier or a more complex reference which will be eventually subject to [dynamic allocation](#dynamic-allocation).

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`reference assignment-operator expression;`</td>

</tr>

</tbody>

</table>

**Reference:**  
The reference usually has to point to a specific location in the store which eventually can be created by the [dynamic allocation](#dynamic-allocation) procedure for arrays and structures. The most basic type of reference is an identifier which already exists or will be automatically created in the environment. A more complex reference is composed out of an identifier and a sequence of brackets and dot operators to indicate a specific location inside a compound data type value.  
**Assignment-operator:**  
There are several assignment operators which behave suggestively to their representation. The most basic assignment operator is represented through an equal sign `=`, denoting that the value in the right side will be simply copied to the location suggested by the reference in the left side. The table below shows all the assignment operators and their behaviors:

<table border="1">

<tbody>

<tr>

<th>Assignment operator</th>

<th>Representation</th>

<th>Description</th>

</tr>

<tr>

<td>Simple assign</td>

<td>`=`</td>

<td>Assigns the value without modifing it</td>

</tr>

<tr>

<td>Addition assign</td>

<td>`+=`</td>

<td>Assigns the result from the addition operation between the left-value and the specified right-value</td>

</tr>

<tr>

<td>Subtraction assign</td>

<td>`-=`</td>

<td>Assigns the result from the subtraction operation between the left-value and the specified right-value</td>

</tr>

<tr>

<td>Multiplication assign</td>

<td>`*=`</td>

<td>Assigns the result from the multiplication operation between the left-value and the specified right-value</td>

</tr>

<tr>

<td>Division assign</td>

<td>`/=`</td>

<td>Assigns the result from the division operation between the left-value and the specified right-value</td>

</tr>

<tr>

<td>Mod assign</td>

<td>`%=`</td>

<td>Assigns the result from the mod operation between the left-value and right-value</td>

</tr>

<tr>

<td>Left shift assign</td>

<td>`<<=`</td>

<td>Assigns the result from the left shift operation between the left-value and right-value</td>

</tr>

<tr>

<td>Right shift assign</td>

<td>`>>=`</td>

<td>Assigns the result from the right shift operation between the left-value and right-value</td>

</tr>

<tr>

<td>Bitwise and assign</td>

<td>`&=`</td>

<td>Assigns the result from the bitwise and operation between the left-value and right-value</td>

</tr>

<tr>

<td>Bitwise or assign</td>

<td>`|=`</td>

<td>Assigns the result from the bitwise or operation between the left-value and right-value</td>

</tr>

</tbody>

</table>

**Expression:**  
The expression should evaluate to the value which is desired to be assigned to the specified reference. As previously stated, the data type of the result shouldn't respect any limitations due to the [dynamic allocation](#dynamic-allocation) feature.  
**Examples:**  

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Assignment</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> [1, 2, 3]`</td>

<td>`a = true;`</td>

<td>`a |-> true`</td>

</tr>

<tr>

<td>`a |-> "abc"`</td>

<td>`a += "def";`</td>

<td>`a |-> "abcdef"`</td>

</tr>

<tr>

<td>`a |-> 10.4`</td>

<td>`a -= 2.7 * 2;`</td>

<td>`a |-> 5.0`</td>

</tr>

<tr>

<td>`a |-> 2`</td>

<td>`a *= (1 << 1) + 1;`</td>

<td>`a |-> 6`</td>

</tr>

<tr>

<td>`a |-> 13`</td>

<td>`a /= (6 >> 1);`</td>

<td>`a |-> 4`</td>

</tr>

<tr>

<td>`a |-> 13`</td>

<td>`a %= 1 + 1 + 1;`</td>

<td>`a |-> 1`</td>

</tr>

<tr>

<td>`a |-> 5`</td>

<td>`a <<= 6 * 2 / 4;`</td>

<td>`a |-> 40`</td>

</tr>

<tr>

<td>`a |-> 47`</td>

<td>`a >>= 8 % 5;`</td>

<td>`a |-> 5`</td>

</tr>

<tr>

<td>`a |-> 5`</td>

<td>`a &= a + 1;`</td>

<td>`a |-> 4`</td>

</tr>

<tr>

<td>`a |-> 6`</td>

<td>`a |= a - 1;`</td>

<td>`a |-> 7`</td>

</tr>

<tr>

<td>`a |-> [1, 2, 3, 4]`</td>

<td>`a[2] = 5;`</td>

<td>`a |-> [1, 2, 5, 4]`</td>

</tr>

<tr>

<td>`a |-> {x -> 3 y -> 2}`</td>

<td>`a.x = 7;`</td>

<td>`a |-> {x -> 7 y -> 2}`</td>

</tr>

<tr>

<td>`a |-> [1, {x -> 3 y -> 2}, 2, 3]`</td>

<td>`a[1].y = 7;`</td>

<td>`a |-> [1, {x -> 3 y -> 7}, 2, 3]`</td>

</tr>

<tr>

<td>`a |-> {x -> [1, 2, 3] y -> 2}`</td>

<td>`a.x[1] = 7;`</td>

<td>`a |-> {x -> [1, 7, 3] y -> 2}`</td>

</tr>

<tr>

<td></td>

<td>`a[0][2].x[2].y = 7;`</td>

<td>`a |-> [[?, ?, {x -> [?, ?, {y -> 7}]}]]`</td>

</tr>

</tbody>

</table>

</section>

<section id="function-call">

#### 2.6.1.2 Function Call

The function call statement is used in order to execute a specific function whose return value is not intended to be used in any expression. It is recommended to run in this way only the functions which do not return values. As any function call, this should respect the norms described in the [function-call](#function-call-stmt) section: match the name of the function, the number of parameters and pass only references to output parameters. Note that this statement can be used in order to also call [builtin functions](#builtin-functions) like `print`.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`function-call;`</td>

</tr>

</tbody>

</table>

**Function-call:**  
This is the only part of the statement which should be defined. The definition is already described in the [function declaration](#function-declaration) section.  
**Examples:**  

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Function Call</th>

<th>Description</th>

<th>Final configuration</th>

</tr>

<tr>

<td></td>

<td>`print([1, 2, 3]);`</td>

<td>Use the print builtin function in order to print `[1, 2, 3]`</td>

<td></td>

</tr>

<tr>

<td>`a |-> 15 b |-> 12 c |-> 0`</td>

<td>`gcd(a, b);`</td>

<td>Presume that the custom gcd function computes the greatest common division of _a_ and _b_ and assigns it to _c_</td>

<td>`a |-> 15 b |-> 12 c |-> 3`</td>

</tr>

<tr>

<td>`a |-> 2 b |-> 3`</td>

<td>`swap(a, b);`</td>

<td>Presume that the custom swap function interchanges the values of _a_ and _b_</td>

<td>`a |-> 3 b |-> 2`</td>

</tr>

<tr>

<td>`a |-> [5, 2, 4, 1, 3]`</td>

<td>`sort(a);`</td>

<td>Presume that the custom sort function sorts the elements of _a_ in-place</td>

<td>`a |-> [1, 2, 3, 4, 5]`</td>

</tr>

</tbody>

</table>

</section>

<section id="method-call">

#### 2.6.1.3 Method Call

The method call statement is used in order to execute a specific [builtin method](#builtin-methods) over a given target value. Is is not recommended to use [query builtin methods](#query-builtin-methods) in this fashion as they will have no effect after all. This is mainly meant to be used together with [update builtin methods](#update-builtin-methods).

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`method-call;`</td>

</tr>

</tbody>

</table>

**Method-call:**  
This is the only part of the statement which should be defined. The definition is already described in the [methods](#builtin-methods) section.  
**Examples:**  

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Method Call</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> [1, 2, 3]`</td>

<td>`a.pushBack(4);`</td>

<td>`a |-> [1, 2, 3, 4]`</td>

</tr>

<tr>

<td>`a |-> [1, <1, 2, 3>, 3]`</td>

<td>`a[1].popBack();`</td>

<td>`a |-> [1, <1, 2>, 3]`</td>

</tr>

<tr>

<td>`a |-> {x -> [1, 2, 3] y -> [1]}`</td>

<td>`a.x.popFront();`</td>

<td>`a |-> {x -> [2, 3] y -> [1]}`</td>

</tr>

</tbody>

</table>

</section>

<section id="id-instruction">

#### 2.6.1.4 Increment/Decrement

The increment/decrement statement is a sugar syntax for a simple assignment. This makes use of the [increment/decrement](#id-operator) operator described in the expressions section. The meaning of each syntax is related to the meaning of the operator used: increment or decrement, prefix or postfix.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`reference++;`</td>

</tr>

<tr>

<td>`reference--;`</td>

</tr>

<tr>

<td>`++reference;`</td>

</tr>

<tr>

<td>`--reference;`</td>

</tr>

</tbody>

</table>

</section>

**Reference:**  
The reference usually has to point to a specific location in the store which eventually can be created by the [dynamic allocation](#dynamic-allocation) procedure for arrays and structures. The most basic type of reference is an identifier which already exists or will be automatically created in the environemnt. A more complex reference is composed out of an identifier and a sequence of brackets and dot operators to indicate a specific location inside a compound data type value.  
**Examples:**  

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Increment/Decrement</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> 5`</td>

<td>`a++;`</td>

<td>`a |-> 6`</td>

</tr>

<tr>

<td>`a |-> 5.5`</td>

<td>`++a;`</td>

<td>`a |-> 6.5`</td>

</tr>

<tr>

<td>`a |-> 5.5`</td>

<td>`a--;`</td>

<td>`a |-> 4.5`</td>

</tr>

<tr>

<td>`a |-> 5`</td>

<td>`--a;`</td>

<td>`a |-> 4`</td>

</tr>

</tbody>

</table>

</section>

<section id="compound-intructions">

### 2.6.2 Compound instructions

Compound instructions are used in order to group several statement into a single one. The execution is still sequential; basically there is no impact on efficiency when using compound instructions. The main reason to use those is to allow the developer to put multiple statements inside a complex statement like a conditional or repetitive instruction. The syntax is intuitive: one should enclose the sequence of statement inside curly braces.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`{ statements }`</td>

</tr>

</tbody>

</table>

**Statements:**  
The statement component is a list of statements which are meant to be grouped inside the compound instruction. There is no restriction whatsoever on the type of statements. **Examples:**  

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Assignment</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> 5`</td>

<td>`{  
   a = 5;  
   a = 8;  
}`</td>

<td>`a |-> 8`</td>

</tr>

<tr>

<td>`a |-> 5.5`</td>

<td>`{  
   a += 1;  
   print(a);  
   a -= 2;  
}`</td>

<td>`a |-> 4.5`</td>

</tr>

</tbody>

</table>

</section>

<section id="conditional-instruction">

### 2.6.3 Conditional instruction - if/else

The conditional instruction is used in order to put a condition over the execution of a statement (or implicitly a sequence of statements if the compound instruction is used). The conditioning is based on an expression which should evaluate to a bool value (the use of any other kind of data type value will result into an error). In case the execution should choose between two statements based on a condition, the `if` and `else` keywords should be used. Otherwise, meaning that only one statement should be be executed or not, it is enough to use only the `if` keyword.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`if (bool-expression) statement1`</td>

</tr>

<tr>

<td>`if (bool-expression) statement1 else statement2`</td>

</tr>

</tbody>

</table>

**Bool-expression:**  
The bool-expression component refers to the condition used for the conditional instruction. It is clear the fact that this expression should evaluate to a bool value. In case the expression evaluates to `true`, then `statement1` will be executed. Otherwise, it depends upon the syntax used. If no `else` keyword is used, then nothing happens (the expression evaluates to `false`). In case the `else` keyword is used and the expression evaluates to `false`, then `statement2` will be executed.  
**Statement1 and statement2:**  
Statement1 refers to the statement which will be executed in case the expression evaluates to `true`. This can be any kind of statement (compound instruction included and even recommended). Statement2 refers to the statement which will be executed in case the `else` keyword is used and the expression evaluates to `false`. This also can represent any kind of statement (compound instruction included and even recommended).  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Conditional instruction</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> 5`</td>

<td>`if (a % 2 == 0)  
   b = "a is even";  
else  
   b = "a is odd";`</td>

<td>`a |-> 5  
b |-> "a is odd"`</td>

</tr>

<tr>

<td>`a |-> 10`</td>

<td>`if (a % 2 == 0)  
   b = "a is even";  
else  
   b = "a is odd";`</td>

<td>`a |-> 5  
b |-> "a is even"`</td>

</tr>

<tr>

<td>`a |-> 12345`</td>

<td>`if (a > 100)  
   a = 100;`</td>

<td>`a |-> 100`</td>

</tr>

<tr>

<td>`a |-> 24`</td>

<td>`if (a > 100)  
   a = 100;`</td>

<td>`a |-> 24`</td>

</tr>

<tr>

<td>`a |-> 2  
b |-> 5`</td>

<td>`if (a > 0 && b > 0)  
{  
   a = -a;  
   b = -b;  
}`</td>

<td>`a |-> -2  
b |-> -5`</td>

</tr>

<tr>

<td>`a |-> -2  
b |-> -100`</td>

<td>`if (a > 0 && b > 0)  
{  
   a = -a;  
   b = -b;  
}  
else  
{  
   a = 0;  
   b = 1;  
}`</td>

<td>`a |-> 0  
b |-> 1`</td>

</tr>

</tbody>

</table>

</section>

<section id="repetitive-instrictions">

### 2.6.4 Repetitve instructions

<section id="while-instruction">

#### 2.6.4.1 While instruction

The while instruction is a repetitive statement with initial check which will execute a specific statement multiple times until a given condition evaluates to `false`. Note that the condition provided should always evaluate to a bool value, otherwise an error will be displayed. The statement can be of any type as there is no restriction over it (the statement can be even a compound instruction which is in fact recommended).

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`while (bool-expression) statement`</td>

</tr>

</tbody>

</table>

**Bool-expression:**  
The bool-expression component refers to the condition used for the while instruction. It is clear that this expression should evaluate to a bool value. Before the first iteration, the expression is evaluated. In case it evaluates to `true` then the statement is executed. Otherwise the process is halted and the while instruction is skipped. After each iteration, the condition is re-evaluated following the same behavior: if the condition evaluates to `true` the next iteration is triggered. Otherwise, the looping process ends and the while instruction is skipped.  
**Statement:**  
Statement refers to the component which should be executed every time the expression evaluates to `true`. Note that the statement can be of any kind. Due to instruction's definition, there are cases in which this statement will never be executed.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>While instruction</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> 156`</td>

<td>`while (a > 100)  
   a--;`</td>

<td>`a |-> 100`</td>

</tr>

<tr>

<td>`a |-> 28`</td>

<td>`while (a > 100)  
   a--;`</td>

<td>`a |-> 28`</td>

</tr>

<tr>

<td>`a |-> 1  
b |-> 10`</td>

<td>`while (abs(a - b) > 5 && a < b)  
{  
   a++;  
   b--;  
}`</td>

<td>`a |-> 3  
b |-> 8`</td>

</tr>

<tr>

<td>`a |-> 15  
b |-> 12`</td>

<td>`while (b > 0)  
{  
   r = a % b;  
   a = b;  
   b = r;  
}`</td>

<td>`a |-> 3  
b |-> 0  
r |-> 0`</td>

</tr>

</tbody>

</table>

</section>

<section id="do-while-intruction">

#### 2.6.4.2 Do-while instruction

The do-while instrucion is a repetitive statement with final check which will execute a specific statement multiple times until a given condition evaluates to `false`. Note that the condition provided should always evaluate to a bool value, otherwise an error will be displayed. The statement can be of any type as there is no restriction over it (the statement can be even a compound instruction which is in fact recommended). Comparing to a simple while instruction, the do-while instruction evaluates the condition only at the end. This means that the statement will be executed at least once.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`do statement while (bool-expression);`</td>

</tr>

</tbody>

</table>

**Bool-expression:**  
The bool-expression component refers to the condition used for the do-while instruction. It is clear the fact that this expression should evaluate to a bool value. The first iteration will be done without checking the condition. After each iteration, the condition is evaluated: if the condition evaluates to `true` the next iteration is triggered. Otherwise, the looping process ends and the while instruction is skipped.  
**Statement:**  
Statement refers to the component which should be executed every time the expression evaluates to `true`. Note that the statement can be of any kind. Due to instruction's definition, the statement will execute at least once no matter the condition.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Do-while instruction</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> 156`</td>

<td>`do  
   a--;  
while (a > 100);`</td>

<td>`a |-> 100`</td>

</tr>

<tr>

<td>`a |-> 28`</td>

<td>`do  
   a--;  
while (a > 100);`</td>

<td>`a |-> 27`</td>

</tr>

<tr>

<td>`a |-> 5  
b |-> 5`</td>

<td>`do  
{  
   a++;  
   b--;  
}  
while (abs(a - b) > 5 && a < b);`</td>

<td>`a |-> 6  
b |-> 4`</td>

</tr>

<tr>

<td>`a |-> 15  
b |-> 12`</td>

<td>`do  
{  
   r = a % b;  
   a = b;  
   b = r;  
}  
while (b > 0);`</td>

<td>`a |-> 3  
b |-> 0  
r |-> 0`</td>

</tr>

</tbody>

</table>

</section>

<section id="repeat-until">

#### 2.6.4.3 Repeat-until intruction

The repeat-until instruction is a repetitive statement with final check which will execute a specific statement multiple times until a given condition evaluates to `true`. Note that the condition provided should always evaluate to a bool value, otherwise an error will be displayed. The statement can be of any type as there is no restriction over it (the statement can be even a compound instruction which is in fact recommended). Comparing to a do-while instruction, the do-while is halted when the condition evaluates to `false`. The repeat-until statement is halted when the condition is evaluated to `true`

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`repeat statement until (bool-expression);`</td>

</tr>

</tbody>

</table>

**Bool-expression:**  
The bool-expression component refers to the condition used for the repeat-until instruction. It is clear the fact that this expression should evaluate to a bool value. The first iteration will be done without checking the condition. After each iteration, the condition is evaluated: if the condition evaluates to `false` the next iteration is triggered. Otherwise, the looping process ends and the while instruction is skipped.  
**Statement:**  
Statement refers to the component which should be executed every time the expression evaluates to `false`. Note that the statement can be of any kind. Due to instruction's definition, the statement will execute at least once no matter the condition.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Repeat-until instruction</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`a |-> 156`</td>

<td>`repeat  
   a--;  
until (a > 100);`</td>

<td>`a |-> 155`</td>

</tr>

<tr>

<td>`a |-> 234`</td>

<td>`repeat  
   a--;  
until (a == 100);`</td>

<td>`a |-> 100`</td>

</tr>

<tr>

<td>`a |-> -10  
b |-> 10`</td>

<td>`repeat  
{  
   a++;  
   b--;  
}  
until (abs(a - b) < 5);`</td>

<td>`a |-> -2  
b |-> 2`</td>

</tr>

<tr>

<td>`a |-> 15  
b |-> 12`</td>

<td>`repeat  
{  
   r = a % b;  
   a = b;  
   b = r;  
}  
until (b == 0);`</td>

<td>`a |-> 3  
b |-> 0  
r |-> 0`</td>

</tr>

</tbody>

</table>

</section>

<section id="for-instruction">

#### 2.6.4.4 For instruction

The for instruction is a repetitive statement with initial check which will execute a specific statement multiple times until a given condition evaluates to `true`. Note that the condition provided should always evaluate to a bool value, otherwise an error will be displayed. The statement can be of any type as there is no restriction over it (the statement can be even a compound instruction which is in fact recommended). Comparing to a while instruction, the for instruction also provides support for initial assignment (oftenly used for initializing an iterator) and support for intermediary assignment or increase/decrease (oftenly used to change the iterator).

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`for (initial-assign; bool-expression; intermediary-assign) statement`</td>

</tr>

<tr>

<td>`for (initial-assign; bool-expression; increase/decrease) statement`</td>

</tr>

</tbody>

</table>

**Bool-expression:**  
The bool-expression component refers to the condition used for the for instruction. It is clear the fact that this expression should evaluate to a bool value. At first, the `initial-assign` is executed. Before the first iteration, the expression is evaluated. In case it evaluates to `true` then the statement is executed. Otherwise the process is halted and the for instruction is skipped. After each iteration, the condition is re-evaluated following the same behavior: if the condition evaluates to `true` the next iteration is triggered. Otherwise, the looping process ends and the while instruction is skipped. Note that before the expression is re-evaluated, the `intermediary-assign` is executed.  
**Initial-assign:**  
The initial assign is used in order to assign to an eventual iterator a value. This will be executed before anything else. Note that the initial assign can be omitted.  
**Intermediary-assign:**  
The intermediary assign is executed after each loop before the expression is re-evaluated. This should be used in order to change the iterator in a more complex way than an increase/decrease (which can be done with the other syntax version).  
**Increase/Decrease:**  
The increase/decrease is semantically the same thing as a intermediary-assign. Instead of using the assignment specific syntax, this component implies that one can change the iterator with a simple increase/decrease operator.  
**Statement:**  
Statement refers to the component which should be executed every time the expression evaluates to `true`. Note that the statement can be of any kind. Due to instruction's definition, there are cases in which this `statement` will never be executed.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>For instruction</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`for(i = 1; i <= 10; i++)  
   s += i;`</td>

<td>`s |-> 55  
i |-> 11`</td>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`for(; s < 10; s++)  
   s *= 2;`</td>

<td>`s |-> 15`</td>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`for(i = 1; i <= 10; i += 2)  
   s += i;`</td>

<td>`s |-> 25  
i |-> 11`</td>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`for(i = 1; i != 5 && i < 100; i++)  
   s += i;`</td>

<td>`s |-> 10  
i |-> 5`</td>

</tr>

<tr>

<td></td>

<td>`for(s = 0; false; s = 10)  
   s += 2;`</td>

<td>`s |-> 0`</td>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`for(i = 10; i >= 1; i--)  
{  
   s += i;  
   s *= 2;  
}  
`</td>

<td>`s |-> 18434  
i |-> 0`</td>

</tr>

</tbody>

</table>

</section>

<section id="foreach-instruction">

#### 2.6.4.5 Foreach instruction

The foreach instruction is a repetitive statement which does not depend upon a given conditional expression. The foreach instruction is meant to be used when one wants to sequentially access the elements of an iterable compound data type value. The statement will assign a given variable to each element from the collection given and afterwards will execute the underlying statement. Note that the values do not reference the original ones inside the data type value (this means that any modification on the foreach variable won't take effect in the original structure).

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`foreach id in iterable statement`</td>

</tr>

</tbody>

</table>

**Id:**  
The id represent the variable which is meant to be used in order to access the given iterable. This variable can be used afterwards in the underlying statement. The denoted variable shouldn't be necessarily initialized in any way - it will be dynamically assigned if not already in the environment.  
**Iterable:**  
The iterable component represent the value which is meant to be iterated. There are only three data type values which are eligible for this operation: array, list and set. The order in which the elements will be iterated depends upon the way in which they are stored. For the array and list data types, the elements will be iterated normally from the lower index to the higher index. The sets however are iterated randomly (however, multiple iterations can iterate the set in the same order).  
**Statement:**  
Statement refers to the component which will be executed multiple types. Note that there is no limitation on the type of the statement (it can be a compound instruction). The number of executions is equal to the size of the iterated value. Each iteration will change the environment (as the iterator itself will be changed) so the statement will work on different values of `id` each time.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Foreach instruction</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`A |-> [1, 2, 3]  
s |-> 0`</td>

<td>`foreach x in A  
   s += x;`</td>

<td>`A |-> [1, 2, 3]  
s |-> 6  
x |-> 3`</td>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`foreach x in {5, 2, 3, 4}  
   s = s * 10 + x;`</td>

<td>`s |-> 2354  
x |-> 4`</td>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`foreach x in <5, 2, 3, 4>  
{  
   s = s * 10 + x;  
   A[x] = 1;  
}`</td>

<td>`A |-> [?, ?, 1, 1, 1, 1]  
s |-> 5234  
x |-> 4`</td>

</tr>

<tr>

<td>`s |-> 0  
A |-> [0, 0, 0, 0, 0]`</td>

<td>`foreach x in {1, 2, 3} U {2, 3, 4}  
{  
   s += x;  
   A[x]++;  
}`</td>

<td>`A |-> [0, 1, 1, 1, 1]  
s |-> 10  
x |-> 1`</td>

</tr>

</tbody>

</table>

</section>

<section id="break-continue">

#### 2.6.4.6 Break and continue instruction

The break and continue instructions are not repetitive statements themselves. They are controlling the looping in a sense in which a continue statement can halt the execution of a loop while the break statement halts the execution of the entire lopping structure itself. They should be used when only inside of a looping statement (but not necessarily directly inside - it can be enclosed in a conditional statement for example). These only take effect on the closest looping statement, while the outer ones are not effected.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`continue;`</td>

</tr>

<tr>

<td>`break;`</td>

</tr>

</tbody>

</table>

**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Foreach instruction</th>

<th>Final configuration</th>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`while (s < 10)  
{  
   s++;  
   if (s == 5)  
   {  
      break;  
   }  
}`</td>

<td>`s |-> 5`</td>

</tr>

<tr>

<td>`s |-> 0`</td>

<td>`for (i = 1; i < 5; i++)  
{  
   if (i == 3)  
   {  
      continue;  
   }  
   s = s * 10 + i;  
}`</td>

<td>`s |-> 124  
i |-> 5`</td>

</tr>

<tr>

<td>`s |-> 0  
i |-> 1`</td>

<td>`do  
{  
   if (i == 3)  
   {  
      break;  
   }  
   s = s * 10 + i;  
   i++;  
}  
while (i < 5);`</td>

<td>`s |-> 12  
i |-> 3`</td>

</tr>

<tr>

<td>`s |-> 0  
i |-> 1`</td>

<td>`repeat  
{  
   i++;  
   if (i == 3)  
   {  
      continue;  
   }  
   s = s * 10 + i;  
}  
until (i == 5);`</td>

<td>`s |-> 245  
i |-> 5`</td>

</tr>

<tr>

<td>`s |-> 0  
A |-> [5, 7, 2, 3, 9]`</td>

<td>`foreach x in A  
{  
   if (i == 3)  
   {  
      break;  
   }  
   s = s * 10 + x;  
}`</td>

<td>`A |-> [5, 7, 2, 3, 9]  
s |-> 572  
x |-> 3`</td>

</tr>

</tbody>

</table>

</section>

</section>

<section id="nondeterministic-instruction">

### 2.6.5 Nondeterministic instructions

<section id="choose-instruction">

#### 2.6.5.1 Choose/such that instruction

The choose statement is the main tool to trigger a nondeterministic execution. A choose statement nondeterministically chooses an element from a given iterable value and assigns it to a specified variable. One can also specify an expression which should evaluate to a bool value and can be used as a hint for the statement to choose only values validating the expression. If the choose instruction can't find a suitable value, the execution will result in failure.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`choose id in iterable;`</td>

</tr>

<tr>

<td>`choose id in iterable s.t. expression;`</td>

</tr>

</tbody>

</table>

We can consider the first syntax version as a sugar syntax for the case when one doesn't want to put constraints on the selected element: `choose id in iterable s.t. true;` is equivalent to `choose id in iterable;`  
**Id:**  
The id is the component which defines the variable which will be used to store the chosen value selected by the choose statement from the iterable value.  
**Iterable:**  
The iterable is a compound data type value which can be normally iterated and is valid for such operation: array, list and set. The data type used for this is totally irrelevant. However, an empty iterable will always cause a failure in the execution. For the choose to succeed, one should provide a non-empty iterable which eventually has at least one element satisfying the such that clause.  
**Expression:**  
The expression is not mandatory as it can be seen in the first syntax version. If such expression is defined, the choose statement will only assign the given variable a value which also makes the expression evaluate to `true`. If the expression invalidates all the elements from the list, the execution will fail.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Choose/such that instruction</th>

<th>Final configuration (nondeterministic)</th>

<th>Success/Failure</th>

</tr>

<tr>

<td></td>

<td>`choose x in {1, 2, 3} U {2, 3, 4};`</td>

<td>`x |-> 3`</td>

<td>`success`</td>

</tr>

<tr>

<td></td>

<td>`choose x in {};`</td>

<td></td>

<td>`failure`</td>

</tr>

<tr>

<td>`A |-> [1, 2, 3, 4, 5]`</td>

<td>`choose x in A;`</td>

<td>`A |-> [1, 2, 3, 4, 5]  
x |-> 1`</td>

<td>`success`</td>

</tr>

<tr>

<td></td>

<td>`choose x in <1..10> s.t. x % 2 == 0;`</td>

<td>`x |-> 6`</td>

<td>`success`</td>

</tr>

<tr>

<td></td>

<td>`choose x in {1, 3, 5, 7} s.t. x % 2 == 0;`</td>

<td></td>

<td>`failure`</td>

</tr>

<tr>

<td></td>

<td>`choose x in <1..10> s.t. x % 2 == 1;`</td>

<td>`x |-> 5`</td>

<td>`success`</td>

</tr>

<tr>

<td></td>

<td>`choose x in [4, 3, 2, 1] s.t. x > 4;`</td>

<td></td>

<td>`failure`</td>

</tr>

</tbody>

</table>

</section>

<section id="success-failure">

#### 2.6.5.2 Success and failure instructions

The success and failure statements are used to halt the entire execution of a program. These should be used only in nondeterministic executions in order to symbolize the fact that a selection branch fails or succeeds. An execution can also fail due to the "such that" clause inside the choose statement. However, if one can't decide at that point if a branch should fail or not, it should use the failure statement afterwards. Opposite to this, the success statement marks the end of a branch in a desired state.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`failure;`</td>

</tr>

<tr>

<td>`success;`</td>

</tr>

</tbody>

</table>

**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Success/Failure Instructions</th>

<th>Final configuration (nondeterministic)</th>

<th>Success/Failure</th>

</tr>

<tr>

<td></td>

<td>`choose x in {1, 2, 3, 4};  
if (x <= 2)  
   failure;  
a = x;  
x = -2;  
success;`</td>

<td>`x |-> 1`</td>

<td>`failure`</td>

</tr>

<tr>

<td></td>

<td>`choose x in {1, 2, 3, 4};  
if (x <= 2)  
   failure;  
a = x;  
x = -2;  
success;`</td>

<td>`a |-> 3  
x |-> -2`</td>

<td>`success`</td>

</tr>

</tbody>

</table>

</section>

</section>

<section id="probabilistic-instruction">

### 2.6.6 Probabilistic instructions

<section id="random-function">

#### 2.6.6.1 Random builtin function

Beside the classic [builtin functions](#builtin-functions), which are used in deterministic executions, the `random` builtin function is the main way to trigger a probabilistic execution. It is used to get a number in a specified range with uniform distribution. That being said, this is a returning function so it should be used inside expressions.  

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`random(right-limit)`</td>

</tr>

</tbody>

</table>

**Right-limit**  
This limit represents the upper bound of the selection interval. Note that the lower bound is always 1.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Random Function</th>

<th>Final configuration (nondeterministic)</th>

</tr>

<tr>

<td></td>

<td>`x = random(5);`</td>

<td>`x |-> 1 with 20% probability`</td>

</tr>

<tr>

<td></td>

<td>`x = random(5);`</td>

<td>`x |-> 4 with 20% probability`</td>

</tr>

<tr>

<td>`a |-> 1`</td>

<td>`c = random(a);`</td>

<td>`a |-> 1  
c |-> 1 with 100% probability`</td>

</tr>

</tbody>

</table>

</section>

<section id="uniform-instruction">

#### 2.6.6.2 Uniform instruction

The uniform instruction is the probabilistic version of the nondeterministic choose statement. The uniform instruction itself has the same syntax as the choose statement, but it used the uniform keyword in the beginning. The major difference is that this uniform statement returns a number from the given source with uniform distribution.  

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`uniform id in iterable;`</td>

</tr>

<tr>

<td>`uniform id in iterable s.t. expression;`</td>

</tr>

</tbody>

</table>

We can consider the first syntax version as a sugar syntax for the case when one doesn't want to put constraints on the selected element: `uniform id in iterable s.t. true;` is equivalent to `uniform id in iterable;`  
**Id:**  
The id is the component which defines the variable which will be used to store the value selected by the uniform statement from the iterable value.  
**Iterable:**  
The iterable is a compound data type value which can be normally iterated and is valid for such operation: array, list and set. The data type used for this is totally irrelevant. However, an empty iterable will always cause a failure in the execution. For the uniform to succeed, one should provide a non-empty iterable which eventually has at least one element satisfying the such that clause.  
**Expression:**  
The expression is not mandatory as it can be seen in the first syntax version. If such expression is defined, the uniform statement will only assign the given variable a value which also makes the expression evaluate to `true`. If the expression invalidates all elements from the list, the execution will fail.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Initial configuration</th>

<th>Uniform/such that instruction</th>

<th>Final configuration (probabilistic)</th>

</tr>

<tr>

<td></td>

<td>`uniform x in {1, 2, 3} U {2, 3, 4};`</td>

<td>`x |-> 3 with 25% probability`</td>

</tr>

<tr>

<td>`A |-> [1, 2, 3, 4, 5]`</td>

<td>`uniform x in A;`</td>

<td>`A |-> [1, 2, 3, 4, 5]  
x |-> 1 with 20% probability`</td>

</tr>

<tr>

<td></td>

<td>`uniform x in <1..10> s.t. x % 2 == 0;`</td>

<td>`x |-> 6 with 20% probability`</td>

</tr>

<tr>

<td></td>

<td>`uniform x in <1..10> s.t. x % 2 == 1;`</td>

<td>`x |-> 5 with 20% probability`</td>

</tr>

</tbody>

</table>

</section>

</section>

</section>

</section>

<section id="options">

# 3 Options

<section id="option-a">

## 3.1 Setting the algorithm to be run

This option is the most important as it defines the file which should be parsed. One can select a single file as an entry-point. However, if there are several files which are to be taken in consideration, make sure to use the [include directive](#preprocessing) in order to copy all the content needed in a single file which will be at the end executed. By copy, one should understand the automatic preprocessing stage done by the Alk interpreter. The files on the disk won't be modified.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`-a "file-path"`</td>

</tr>

</tbody>

</table>

**File-path:**  
This component should be replaced with a proper path toward a file containing an alk algorithm. The interpreter will consider the file there as the entry-point. The path can be either absolute or relative. In case the path is relative, the origin will be the current working directory.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Command line</th>

<th>Description</th>

</tr>

<tr>

<td>`./alki.sh -a "main.alk"`</td>

<td>the option will tell the interpreter to start interpreting the `main.alk` file (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -a "/home/user/work/main.alk"`</td>

<td>the option will tell the interpreter to start interpreting the `/home/user/work/main.alk` file (Linux/Mac)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk"`</td>

<td>the option will tell the interpreter to start interpreting the `main.alk` file (Windows)</td>

</tr>

<tr>

<td>`alki.bat -a "C:\work\main.alk"`</td>

<td>the option will tell the interpreter to start interpreting the `C:\work\main.alk` file (Windows)</td>

</tr>

</tbody>

</table>

</section>

<section id="option-i">

## 3.2 Setting the initial configuration

The initial configuration option will allow the user to set a starting environment. This should be used when testing an algorithm with specific testcases. These testcases should follow the syntax described in the [configuration](#introduction_2) section. The same type of configuration will be eventually showed by the interpreter (if using the [metadata option](#option-m)) and can be used as input for other algorithms.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`-i "configuration"`</td>

</tr>

<tr>

<td>`-i "file-path"`</td>

</tr>

</tbody>

</table>

**Configuration:**  
The configuration can be written inline. This means that the interpreter will parse the value of the option in order to retrieve the configuration. Note that no spaces should be used inside and the string quotes should be skipped using the backslash character.  
**File-path:**  
As an alternative, one can pass the path to a file containing the initial configuration. This is in fact the recommended version as it is more flexible in terms of syntax. The path can be either absolute or relative. If the relative path is used, the origin is the working directory.  
Note that in the examples below, the -a option is required in order to specify an entry-point file and trigger the execution. Also, the extension for the file used as input doesn't matter (in the examples the fictive `.in` extension is used).  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Command line</th>

<th>Description</th>

</tr>

<tr>

<td>`./alki.sh -a "main.alk" -i "a|->12b|->15"`</td>

<td>the option will tell the interpreter to use the specified starting configuration (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -a "main.alk" -i "main.in"`</td>

<td>the option will tell the interpreter to use the content in the `main.in` as starting configuration (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -a "main.alk" -i "/home/user/work/main.in"`</td>

<td>the option will tell the interpreter to use the content in the `/home/user/work/main.in` as starting configuration (Linux/Mac)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk" -i "a|->12b|->15"`</td>

<td>the option will tell the interpreter to use the specified starting configuration (Windows)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk" -i "main.in"`</td>

<td>the option will tell the interpreter to use the content in the `main.in` as starting configuration (Windows)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk" -i "C:\work\main.in"`</td>

<td>the option will tell the interpreter to use the content in the `C:\work\main.in` as starting configuration (Windows)</td>

</tr>

</tbody>

</table>

</section>

<section id="option-p">

## 3.3 Setting the precision

The precision option is used in order to specify the number of digits which should be used after the floating point when using float operations. If this option is not used, the default of 10 is used. In case the precision is not that important, one can set a lower precision like 1 or 2\. If computations with higher precision should be used, one should set this option to numbers greater than 10.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`-p digits`</td>

</tr>

</tbody>

</table>

**Digits:**  
The digits component should be replaced with a valid positive integer. The number here will represent the number of digits after the floating point when float operations are used.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Command line</th>

<th>Description</th>

</tr>

<tr>

<td>`./alki.sh -a "main.alk" -p 2`</td>

<td>the option will tell the interpreter to use a precision of 2 decimals after the floating point (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -a "main.alk" -p 200`</td>

<td>the option will tell the interpreter to use a precision of 200 decimals after the floating point (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -a "main.alk"`</td>

<td>the lack of this option will tell the interpreter to use a precision of 10 decimals after the floating point (Linux/Mac)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk" -p 2`</td>

<td>the option will tell the interpreter to use a precision of 2 decimals after the floating point (Windows)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk" -p 200`</td>

<td>the option will tell the interpreter to use a precision of 200 decimals after the floating point (Windows)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk"`</td>

<td>the lack of this option will tell the interpreter to use a precision of 10 decimals after the floating point (Windows)</td>

</tr>

</tbody>

</table>

</section>

<section id="option-m">

## 3.4 Show the metadata

This option is used in order to trigger the metadata showing. The metadata represents the final configuration and eventually information about the execution: if it was deterministic, probabilistic or nondeterminstic. If the execution was probabilistic, the probability will be printed. Note that this is a boolean option, which means that no value should be assigned to the option. The simple presence of this option will trigger the behavior described.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`-m`</td>

</tr>

</tbody>

</table>

**Examples:**

<table border="1">

<tbody>

<tr>

<th>Algorithm stored in `main.alk`</th>

<th>Command line</th>

<th>Platform</th>

<th>Output</th>

</tr>

<tr>

<td>`a = 8;  
b = 10;  
c = a * b;  
print("abc");`</td>

<td>`./alki.sh -a "main.alk" -m`</td>

<td>Linux/Mac</td>

<td>`"abc"  
a |-> 8  
b |-> 10  
c |-> 80`</td>

</tr>

<tr>

<td>`a = 8;  
choose x in [1..a];  
print(x);`</td>

<td>`./alki.sh -a "main.alk" -m`</td>

<td>Linux/Mac</td>

<td>`5  
a |-> 8  
x |-> 5  
Note that the executed algorithm is nondeterministic.`</td>

</tr>

<tr>

<td>`a = 8;  
x = random(a);  
print(x);`</td>

<td>`./alki.sh -a "main.alk" -m`</td>

<td>Linux/Mac</td>

<td>`5  
a |-> 8  
x |-> 5  
Note that the executed algorithm is probabilistic.  
The probability for this execution is: 0.125`</td>

</tr>

<tr>

<td>`a = 8;  
b = 10;  
c = a * b;  
print("abc");`</td>

<td>`alki.bat -a "main.alk" -m`</td>

<td>Windows</td>

<td>`"abc"  
a |-> 8  
b |-> 10  
c |-> 80`</td>

</tr>

<tr>

<td>`a = 8;  
choose x in [1..a];  
print(x);`</td>

<td>`alki.bat -a "main.alk" -m`</td>

<td>Windows</td>

<td>`5  
a |-> 8  
x |-> 5  
Note that the executed algorithm is nondeterministic.`</td>

</tr>

<tr>

<td>`a = 8;  
x = random(a);  
print(x);`</td>

<td>`alki.bat -a "main.alk" -m`</td>

<td>Windows</td>

<td>`5  
a |-> 8  
x |-> 5  
Note that the executed algorithm is probabilistic.  
The probability for this execution is: 0.125`</td>

</tr>

</tbody>

</table>

</section>

<section id="option-z">

## 3.5 Increase maximum allocation size

This option allows the increasing of the maximum allocation size of one compound data type. All of these dimensions are capped to one billion elements by default, but can be altered through this option. Such capping is a sanity measure to ensure that the dynamic allocation does not overflow. This can somehow limit the memory used by Alk compound data type values.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`-z size`</td>

</tr>

</tbody>

</table>

**Size:**  
The size component should be replaced with a valid positive integer number which will symbolize the maximum number of elements allowed inside one compound data. Note that this does not refer to physical memory, so this number is not the number of bytes or similar.  
**Examples:**

<table border="1">

<tbody>

<tr>

<th>Command line</th>

<th>Description</th>

</tr>

<tr>

<td>`./alki.sh -a "main.alk" -z 2`</td>

<td>the option will tell the interpreter to allow the compound data values to store at most two elements (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -a "main.alk" -p 2000000000`</td>

<td>the option will tell the interpreter to allow the compound data values to store at most 2 billion elements (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -a "main.alk"`</td>

<td>the lac of this option will tell the interpreter to allow the compound data values to store at most 1 billion elements (Linux/Mac)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk" -p 2`</td>

<td>the option will tell the interpreter to allow the compound data values to store at most two elements (Windows)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk" -p 2000000000`</td>

<td>the option will tell the interpreter to allow the compound data values to store at most 2 billion elements (Windows)</td>

</tr>

<tr>

<td>`alki.bat -a "main.alk"`</td>

<td>the lack of this option will tell the interpreter to allow the compound data values to store at most 1 billion elements (Windows)</td>

</tr>

</tbody>

</table>

</section>

<section id="option-e">

## 3.6 Trigger exhaustive execution

The exhaustive execution option is a very powerful feature of Alk. It allows the user to generate multiple executions when using nondeterministic algorithms such that the final result is in fact an exhaustive search over all choices. This is highly valuable as it makes use of multithreading, so an efficient way of computing the results for nondeterminstic algorithms. Note that the option is a boolean option, meaning that it should not have any value assigned to it. The simple presence of this option will tell the interpreter to split the execution when a choose statement is found, such that all choice paths are evaluated in parallel.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`-e`</td>

</tr>

</tbody>

</table>

Note that the output is grouped for each execution, this means that the written lines are separated for each execution path. However, they are not sorted in any way. As a common fact, the shorter executions will be written first, while the executions which are way more complex are written at the end (as they end up later). **Examples:**

<table border="1">

<tbody>

<tr>

<th>Algorithm in `main.alk`</th>

<th>Command line</th>

<th>Platform</th>

<th>Output</th>

</tr>

<tr>

<td>`a = 4;  
choose x in [1..a];  
print(x);`</td>

<td>`./alki.sh -a "main.alk" -e`</td>

<td>Linux/Mac</td>

<td>4  
Note that the executed algorithm is nondeterministic.  
2  
Note that the executed algorithm is nondeterministic.  
1  
Note that the executed algorithm is nondeterministic.  
3  
Note that the executed algorithm is nondeterministic.</td>

</tr>

<tr>

<td>`choose x in [1..3];  
for (i=0; i < pow(10, 4) * x; i++)  
   continue;  
print(x);`</td>

<td>`./alki.sh -a "main.alk" -e`</td>

<td>Linux/Mac</td>

<td>1  
Note that the executed algorithm is nondeterministic.  
2  
Note that the executed algorithm is nondeterministic.  
3  
Note that the executed algorithm is nondeterministic.</td>

</tr>

<tr>

<td>`a = 4;  
choose x in [1..a];  
print(x);`</td>

<td>`alki.bat -a "main.alk" -e`</td>

<td>Windows</td>

<td>4  
Note that the executed algorithm is nondeterministic.  
2  
Note that the executed algorithm is nondeterministic.  
1  
Note that the executed algorithm is nondeterministic.  
3  
Note that the executed algorithm is nondeterministic.</td>

</tr>

<tr>

<td>`choose x in [1..3];  
for (i=0; i < pow(10, 4) * x; i++)  
   continue;  
print(x);`</td>

<td>`alki.bat -a "main.alk" -e`</td>

<td>Windows</td>

<td>1  
Note that the executed algorithm is nondeterministic.  
2  
Note that the executed algorithm is nondeterministic.  
3  
Note that the executed algorithm is nondeterministic.</td>

</tr>

</tbody>

</table>

</section>

<section id="option-h">

## 3.7 Help and version

The help and version options are used in order to retrieve some information not execution related. This is why these are the only options which can be used without providing an entry-point file with the -a option. The help option provides a list of options which can be used and a short description for each of those. The version option will show the current version used of Alk. Note that these are boolean values.

<table border="1">

<tbody>

<tr>

<th>Syntax</th>

</tr>

<tr>

<td>`-h`</td>

</tr>

<tr>

<td>`-v`</td>

</tr>

</tbody>

</table>

**Examples:**

<table border="1">

<tbody>

<tr>

<th>Command line</th>

<th>Description</th>

</tr>

<tr>

<td>`./alki.sh -h`</td>

<td>this will show the list of options and how they should be used (Linux/Mac)</td>

</tr>

<tr>

<td>`./alki.sh -v`</td>

<td>this will show the version of the used Alk (Linux/Mac)</td>

</tr>

<tr>

<td>`alki.bat -h`</td>

<td>this will show the list of options and how they should be used (Windows)</td>

</tr>

<tr>

<td>`alki.bat -v`</td>

<td>this will show the version of the used Alk (Windows)</td>

</tr>

</tbody>

</table>

</section>

</section>

<footer>

**Alk Reference Manual**

written by Lungu Alexandru-Ioan

scientific coordinator Prof. dr. Lucanu Dorel

Faculty of Computer Science, UAIC Iasi

</footer>

</section>