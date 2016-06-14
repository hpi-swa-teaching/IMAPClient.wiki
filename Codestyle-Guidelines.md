## general style guidelines

* code & comments always in English
* as few points as possible...
* if one statement: everything in one line; 
else: opening bracket in first line -> new line-> closing bracket at the end of the last statement
* whitespace before and after every binary operator; e.g.: `(a + b) * c, z @ c`
* cascade: after receiver new line
* getter/setter no additional logic!
* only use getter and setter to access instance variables
* local variables: `| endpoint port address |`
* use of cascades

#### brackets
* whitespace before and after curly brackets `{ windowSpec . buttonSpec }`
* whitespace before and after square brackets, NO whitespace between 2 brackets
`[[ :sig | self inform: sig ] on: Error do: self destruct ]`
* NO whitespace before and after round brackets `(self isTrue)`

## naming

#### camelCase (aVeryGoodMethod)

* variables (local/instance)
* methods
* parameter

#### first letter uppercase (e.g.: Email)

* class names
* class categories
* class variable names

#### everything lowercase and whitespaces (e.g.: not yet classified)

* method categories

## defined names and prefixes

* package: IMAPClient
* categories: IMAPClient-Core, IMAPClient-Tests
* prefix: IC

