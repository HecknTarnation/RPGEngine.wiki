HeckScript is the scripting language used for dialog in this engine. It also supports localization, item management, and battles.  
  
# Text Output  
You can output text in one of two ways: placing text in-between two quotation marks ("Hello World"), using the `loc("localization_key")` method. 
More specifically, anytime a line of code returns a string that isn't used in an expression it will output it.
Ex: `"This will output text."`  
`var t = "This will not output text."`  
`var r = loc(this_also_will_not_output)`  

# Functions
There are many built-in functions available (including the previously mention loc function, which returns a string), but you can also make your own using the `function` keyword.  
Ex:  
<pre lang="heckscript">function myFunction()<br>
&nbsp;&nbsp;...<br>
end</pre>  
  
# Variables  
Variables can be defined by doing `var (name) = (value)`.  
Global variables are defined in the GlobalVars variable in the HeckScript class. They are prefixed with a `$` as such `$global_var`.  
You can put custom global variables by either using the HeckScript class or by doing the following: `$(unique, unused, name) = (value)`.

# Inventory Management
You can access the player's inventory via HeckScript. You can add, view, and remove items from it by using the `add_item(namespace:id)`, `view_inv()`, `remove_item(namespace:id)`.  
The `view_inv()` function returns a ArrayList\<Item\>. You should set this equal to a variable to use it. `remove_item()` will remove the first instance of an item from the inventory.  
