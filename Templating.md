Pongo2 templating is supported in plans. However, the templating is only limited to accessing variables and applying filters to these variables. Templating can be used by calling {{ }} within the plan. To access variables pongo2 template dot notation is needed.  [Here is a list of built in pongo2 filters](https://github.com/flosch/pongo2/blob/master/docs/filters.md).  
  
Here are some supported identifiers which can be used:
```
// 2-Char symbols
"==", ">=", "<=", "&&", "||", "{{", "}}", "{%", "%}", "!=", "<>",
// 1-Char symbol
"(", ")", "+", "-", "*", "<", ">", "/", "^", ",", ".", "!", "|", ":", "=", "%",

"in", "and", "or", "not", "true", "false", "as", "export"
```
<br>
<br>
For more documentation on the pongo2 templating engine, go [here](https://www.florian-schlachter.de/post/pongo2/).  
The example below is all you need though.  

Example:  
```
# Object to access (JSON format)
"vars": {
   "pets": ["dog", "cat", "fish", "mouse"],
   "info": {
      "address": "123 happy",
      "num_pets": 4,
      "flag": true
   }
}

# To access an array use a "object.list.nxd" pattern 
{{ vars.pets.1 }} ==> "dog"
{{ vars.pets.2 }} ==> "cat"

# To access fields is straight forward
# E.G strings return a string, bool returns a bool 
{{ vars.info.address }} ==> "123 happy"
{{ vars.info.flag }} ==> true

# Numbers will always return as a double
{{ vars.info.num_pets }} ==> 4.0000000

# Use a filter to change to an integer
{{ vars.info.num_pets|integer }} ==> 4

# Doing simple logic.  This is how When statements are made.
{{ vars.info.address == "123 happy" }} ==> true
{{ vars.info.num_pets > 10 }} ==> false

# Using filters with parameters
{{ vars.info.pets|add:"turtle" }}
```
