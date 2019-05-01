The grammar of BI-SGX's interpreter is somewhat resemble to Ruby, Python, or Basic.
You can use SGX features without SGXSDK's very heavy burdens, if you use BI-SGX.

## Data type
Currently, you only can use decimal `double` value for user-defined local/global variables.
You can also use decimal `int` value, but it will be converted to `double` when interpreter execute the code.

Exceptionally, some built-in functions support `string` argument. For details, see dedicated wiki page.

``` C
a = 100 // internally converted to double
a = 0200 // "0" will be ignored
a = 3.400
println "Execution Complete." // some built-in functions allow to use string values for arguments.
```

## Variable declaration/Assignment
### local non-array variable
#### Implicit
``` C
a = 200
b = 300
```  
#### Explicit
``` C
var a, b
var c

a = 100
b = 200
c = 300
```

### global non-array variable
Basic is similar to local variables, but append `$` symbol to the head of variable name.
``` C
var $a, $b //explicit

$a = 100
$b = 200

$c = 300 // implicit
```

### array variable
Local/global rule is same as non-array variable, but you must user `var` for array declaration.
``` C
var ary1[10], $ary[5] // Index is available in the range of 0 to 10 in this case

ary1[0] = 500
$ary2[4] = 400
$ary2[6] = -9999 // Error. BoF is detected.
```

Multi dimensional array is currently not supported.

### Force explicit declaration
You can force explicit declaration of variable as with FORTRAN's `IMPLICIT NONE` by describing as following:
``` C
option "var"

var a, b
```
Option must be written in the first line of your source code.

