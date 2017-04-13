## Introduction

These are the general guidelines to follow when writing PHP at Fastspot. You may notice in older or existing projects where these practices aren't always followed. There is some flexibility in the guidelines as well, but it is meant as a way to achieve a common voice across projects. 

* Always use hard tabs (equivalent to 4 spaces)

## PHP Blocks

* When opening a PHP block use full tags. `<?php ?>`
* For any multi-line PHP block place PHP code on the next line after opening the tag with one hard tab over (this is equivalent to four spaces).
* If more than one statement is being made, do not place them on the same line. 

##### Do:
```
<?php
  command(); 
  echo 'this';
?>
```

##### Do Not:
```
<?php echo "hello"; echo "goodbye"; ?>
```

* When echoing a single variable in a block of HTML
* When executing a single command or opening a control structure within a block of HTML

##### Do:

```
<?=$variable?>
```
```
<?php command(); ?>
```
```
<?php if ($this == “that”) { ?>
   ...
<?php } ?>
```

* Always open a PHP block at the current tab depth of the HTML. If you just opened a tag and you’re placing a PHP block on the next line it should be tabbed over.

##### Do:
```
<p>
  <?php
    command();
  ?>
</p>
```

* PHP Blocks should be closed on the same line they are opened on even if the tab delineation has been moved due to control structures inside the block.

##### Do:
```
  <?php
    if ($this == “that”) {
      ...
    }
  ?>
```

* When closing control structures the PHP block should be at the same tab delineation as the block in which the control structure was opened.
* PHP Blocks should never be stacked back to back.

##### Do:
```
<?php
  command();
  command();
  include “whatever.php”;
?>
```

##### Do Not:
``` 
<?php command(); ?>
<?php command(); ?>
<?php include “whatever.php”; ?>
```

## Variables

* When including a variable inside a PHP string, exit the quotations to echo array based variables. Simple strings and numeric values can stay inside quotes. Do not use {$variable["test"]} formatting.

##### Do:
```
<?php
    echo "Testing $variable";
?>
```
```
<?php
    echo "Testing ".$variable["element"];
?>
```

#### Do Not:
```
<?php
    echo "Test {$variable["element"]}";
?>
````

## Control Structures

When opening a control structure in a PHP block, the following formatting should be used:

```
<?php
  if ($this == “that”) {
    command(); 
  } else {
    other(); 
  }
?>
```

###### NOTES

* Control structures should always have a space before and after the parameter parenthesis — this helps delineate the difference between functions and control structures.
* Only closing brackets should be on their own line. Use tab delineation properly to show where a control structure opens and closes.
* Control structures should NOT increase the tab delineation of HTML inside them.
* If you are opening a control structure inside an HTML tag single line logic is allowed if brackets are included, however the ternary operator format is preferred.

##### Do:
```
<div class="<?=($this == "that") ? "good" : "bad" ?>">
```
```
<div class="<? if ($this == "that") { echo "good"; } else { echo "bad"; } ?>">
```

##### Do Not:
```
<div class="<? if ($this == "that") echo "good"; else echo "bad"; ?>">
```

## Alternative Syntax

Usage of the [Alternative Syntax](http://www.php.net/manual/en/control-structures.alternative-syntax.php) should be avoided. 

## Special Control Structures

Certain control structures are treated differently and should not use parentheses. They include: 

* echo
* include / include_once 
* require / require_once

##### Do:

```
echo "this"; 
include "file.php"; 
require "file.php";
```

## Class Instantiation

When creating an instance of a class only include the parentheses if the constructor requires parameters.

##### Do:
```
$instance = new ClassName;
```
```
$instance = new ClassName($parameter);
```

## Functions

Functions should be written as follows:

```
<?php
  function my_function($parameter, $optional_parameter = null) {
    command(); 
  }
?>
```

Functions should be called as follows:

```
<?php
   my_function("parameter");
?>
```

## Strings

Generally, you may use either " or ' to delineate the beginning and end of a string but it is recommended that " is used unless a " or $ is nested inside the text itself. This allows for more consistent variable embedding in strings using the formatting expressed in the Variables section.

* Do not use "Heredoc" or "Nowdoc" formatting for strings.

## Errors, Warnings, Notices

Code should never throw a warning or error. Notices are acceptable, however should be avoided through techniques like variable checking. If code does throw notices ensure that they are not being logged.

## SQL Statements

In any SQL statement, all SQL-language should be all-caps. Column and alias names should be lower case.

```
"INSERT INTO my_table (`column`, `another_column`) VALUES ('this', 'that')"
```