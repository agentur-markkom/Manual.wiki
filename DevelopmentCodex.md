#Development Codex 

##Indentation and line formatting
Indentation is done with <code>tabs</code> (of 2 spaces) - and <code>*not spaces*</code>! The beginning of a line is the only place where tabs are used, in all other places use spaces. Always trim whitespace off the end of a line.

Here's a code snippet which shows the correct usage of tabs and spaces.

```php
public function getSomeResult($x, $y) {  
    return rand($x, $y);  
}
```

## Naming

As a general note, english (or german?) words (or abbreviations if necessary) must be used for all class names, method names, comments, variables names, database table and field names.

When using abbreviations or acronyms remember to make them <code>lower-camel-cased</code> as needed, no all-uppercase stuff.

### Method / Function Names

All method names are written in <code>lowerCamelCase</code>. In order to avoid problems with different filesystems, only the characters <code>a-z</code>, <code>A-Z</code> and <code>0-9</code> are allowed for method names – don't use special characters.

Make method names descriptive, but keep them concise at the same time..

```php
public function myMethod() { ... }
public function someNiceMethodName()  { ... }
public function betterWriteLongMethodNamesThanNamesNobodyUnderstands() { ... }
public function singYmcaLoudly() { ... }
```

### Variable Names

Variable names are written in <code>lowerCamelCase</code> and should be self-explanatory not shortened beyond recognition, but rather longer if it makes their meaning clearer. Use the prefixes <code>i</code>, <code>s</code>, <code>b</code>, <code>a</code> and <code>o</code> for faster recognition of the variable type. 

The following example shows two variables with the same meaning but different naming. You'll surely agree the longer versions are better (don't you ...?).

#### Correct naming of variables

```php
$sRegistry // string
$iValueOfWhatever //int
$bWhatever //bool

$aArgumentsArray //array
$oWhatever //object
```

#### Incorrect naming of variables

```php
$sObjRgstry
$argArr
$cx
```
### Filenames 

All filenames are <code>UpperCamelCase</code>.

## Code Formatting 

### Strings 

In general, we use single quotes to enclose literal strings:

```php
$vision = 'Inspiring people to share';
```

If you'd like to insert values from variables, concatenate strings:

```php
$message = 'Hey ' . $name . ', you look ' . $look . ' today!';
```

A space must be inserted before and after the dot for better readability:

```php
$vision = 'Inspiring people ' . 'to share.';
```

You may break a string into multiple lines if you use the dot operator. You'll have to indent each following line to mark them as part of the value assignment:

```php
$vision = 'Inspiring' .
   'people ' .
   'to ' .
   'share';
```

## if statements

  * There needs to be one space between the if keyword and the opening brace "(" of the test expression
  * After the closing brace ")" of the test expression follows one space before the curly brace "{"
  * else and elseif are on the same line as their corresponding curly braces

#### if statements

```php
if ($something || $somethingElse) {
  doThis();
} else {
  doSomethingElse();
}

if (weHaveALotOfCriteria() === TRUE
      && notEverythingFitsIntoOneLine() === TRUE
      || youJustTendToLikeIt() === TRUE) {
  doThis();

} else {
  ...
}
```

## switch statments

  * There needs to be one space between the if keyword and the opening brace "(" of the test expression
  * After the closing brace ")" of the test expression follows one space before the curly brace "{"
  * break is indented to the same level as case keywords

### switch statements

```php
switch ($something) {
  case 'FOO':
     handleFoo();
  break;
  case 'BAR':
     handleBar();
  break;
  default:
     handleDefault();
}
```

## Code in general

* Always use **<?php** as opening tags (**never only <?**)
* Always use the closing tag **?>** at the end of a file, don't leave it out (this ain't no Zend Framework, dude)
* Never use the shut-up operator @ to suppress error messages. It makes debugging harder, is dirty style and slow as hell
* Prefer strict comparisons whenever possible, to avoid problems with truthy and falsy values that might behave different than what you expect. Here are some examples:

## Examples of good and bad comparisons

```php
if ($bTemplate === true)    // GOOD
if (isset($xTemplate))      // GOOD
if ($xTemplate !== NULL)    // GOOD
if ($xTemplate !== ''))     // GOOD

if (strlen($xTemplate) > 0) // BAD! strlen("-1") is greater than 0
if (is_string($xTemplate) && strlen($xTemplate) > 0) // BETTER

if ($xFoo == $xBar)          // BAD, avoid truthy comparisons
if ($xFoo != $xBar)          // BAD, avoid falsy comparisons
if ($xFoo === $xBar))        // GOOD
if ($xFoo !== $xBar))        // GOOD
```