## Introduction

These are the general guidelines to follow when coding PHP at Fastspot. You may notice in older or existing projects that these aren't always followed. There is some flexibility in the guidelines as well but it is meant as a way to at least make our files look like they weren’t created by 15 people at the same time.

* Always use hard tabs (equivalent to 4 spaces)

JavaScript
We use jQuery (http://www.jquery.com/) for all new projects at Fastspot. Some existing projects may use Prototype (http://www.prototypejs.org). When pushing a project live JavaScript is included as “app.js” or a similar name and minified through BigTree’s $config[“js”] array. Projects should not be pushed live that include a bunch of different JavaScript files in the header.

PHP Blocks
* When opening a PHP block use short tags. `<? ?>`
* For any multi-line PHP block place PHP code on the next line after opening the tag with one hard tab over (this is equivalent to four spaces).

##### Do Not:
```
<?
command(); ?>
```

* If more than one statement is being made, do not place them on the same line. 

##### Do Not:

```
<?
echo “hello”; echo “goodbye”; ?>
```

* When echoing a single variable in a block of HTML: <?=$variable?>
* When executing a single command (or opening a construct) in a block of HTML

```
<? command(); ?>
```

or

```
<? if ($this == “that”) { ?>
```
￼
## Code Standards

* Always open a PHP block at the current tab depth of the HTML. If you just opened a tag and you’re placing a PHP block on the next line it should be tabbed over:

```
<p>
  <?
    command();
  ?>
</p>
```

* PHP Blocks should be closed on the same line they are opened on even if the tab delineation has been moved due to control structures inside the block. For example:
```
  <?
    if ($this == “that”) {
      ...
    }
  ?>

* When closing control structures the PHP block should be at the same tab delineation as the block in which the control structure was opened.
* PHP Blocks should never be stacked back to back.

##### Do Not:

``` 
<? command(); ?>
<? command(); ?>
<? include “whatever.php”; ?>
```

##### Do:

```
<?
command();
command();
include “whatever.php”;
?>
```

## Variables

• When including a variable inside a PHP string, use the following format: <? echo “Testing $variable”; ?>
• If you are echoing an element of an array, exit the quotations to echo the variable: <? echo “Testing “.$variable[“element”].” now”; ?> NOT
<? echo “Testing {$variable[“element”]} now”; ?>
￼PAGE 2 OF 6
￼
￼CODING STANDARDS
￼￼Control Structures
When opening a control structure in a PHP block or JavaScript, the following formatting should be used:
<?
if ($this == “that”) {
command(); } else {
other(); }
?>
NOTES
• Control structures should always have a space before the ( and after the ) — they are not functions and this helps delineate that. The opening { for the control structure should have a space after the ).
• Only closing brackets should be on their own line. Use tab delineation properly to show where a control structure opens and closes.
• Control structures should NOT increase the tab delineation of HTML inside them.
• If you are opening a control structure inside an HTML tag you may combine multiple
commands into one line:
GOOD:
<div class=”<? if ($this == “that”) { echo “good”; } else { echo “bad”; } ?>”>
BAD:
<div class=”<? if ($this == “that”) echo “good”; else echo “bad”; ?>”>
ALTERNATIVE SYNTAX
http://www.php.net/manual/en/control-structures.alternative-syntax.php
Usage of the Alternative Syntax for control structures is limited to inside HTML blocks in single line PHP blocks and only when multiple control structures are NESTED. For example:
<? foreach ($items as $item): ?> <div>
<? if ($this == “that”): ?> <p>Hello</p>
<? endif ?>
</div>
￼PAGE 3 OF 6
￼
￼CODING STANDARDS
￼<? endforeach ?>
If only a single control structure is needed the standard syntax should be used for control structures:
<? foreach ($paragraphs as $item) { ?> <p><?=$item?></p>
<? } ?>
Notes on alternative syntax:
• The semicolon should not be used when closing a control structure on one line.
• The colon following a control structure should immediately follow the closing ).
• This syntax should NEVER be used in a multi-line PHP block. The following is WRONG: <?
foreach ($items as $item): command();
endforeach; ?>
Special Control Structures and Functions
Certain control structures are treated differently. They are: • echo
• include / include_once • require / require_once
These elements should all be called in the following way and should not use parentheses:
echo “this”; include “file.php”; require “file.php”;
Class Instantiation
When creating an instance of a class, if the construct of the class does not expect parameters it should be instanced as follows:
￼￼PAGE 4 OF 6
￼
￼CODING STANDARDS
￼$instance = new ClassName;
If the construct does expect parameters, it should be instanced as follows:
$instance = new ClassName(“parameter”);
Functions
When creating functions they should be drawn as follows:
<?
function my_function($parameter, $optional_parameter = null) {
command(); }
?>
When calling functions, they should be called as follows:
<?
my_function(“parameter”);
?>
Strings
Generally, you may use either “ or ‘ to delineate the beginning and end of a string but it is recommended that “ is used unless a “ or $ is nested inside the text itself. This allows for more consistent variable embedding in strings using the formatting expressed in the Variables section.
• When creating a multi-line string, open the string with a single quote ‘ and use physical newlines instead of using a double quote “ and \n.
• Do not use “Heredoc” or “Nowdoc” formatting for strings.
• When concatenating two strings or strings and variables do not use spaces: <?
$string = 'my “dog” ate '.$cookies.' cookies'; ?>
Errors, Warnings, Notices
Your code should never throw a warning or error. Notices are ok but if you don’t want them you are free to use isset() and similar functions to get rid of them. If your code does have notices ensure that you are not logging them.
￼￼￼PAGE 5 OF 6
￼
CODING STANDARDS
￼￼SQL Statements
In any SQL statement all SQL-language should be all-caps. Variable names should be lower case.
Ex: “INSERT INTO my_table (`column`,`another_column`) VALUES (‘this’,‘that’)”
BigTree Specific
BigTree has been built and expanded to allow you to do things easily and over time has removed the need to do anything “hacky”. With that in mind, please follow the following guidelines:
• If you are using a function inefficiently or confusingly (for example, using a module class’ fetch method with its “where” arguments) there is most likely a cleaner way to do it. If you need to do a SQL query for data that has a module class the query should be made into a descriptive method in the class and called that way.
• If you are including the same templating code in multiple template files it belongs in a layout.
• If you are attempting to do anything you feel is a “hack” ask if there’s a better way first. There
probably is!
• Let BigTree route modules for you even if you’re giving custom routes to elements. Don’t route to a different PHP file yourself in default.php. Just point someone to /details/your- custom-route/ and have details.php handle the details.
• Along the same lines as above, don’t try to do two things in the same PHP file. For example, if you have a form for a module template, have it head to /process/ to let process.php handle processing.
• Place as much query logic / PHP code as possible at the TOP of a template. If you’re going to be pulling news, events, and features for a page, pull them at the top of the PHP file in a single PHP block. Generally keep as much PHP out of the HTML as possible (so you’re really hopefully just doing loops and conditionals in the HTML). This makes it easier for people unfamiliar with PHP to get in and modify the HTML if necessary.