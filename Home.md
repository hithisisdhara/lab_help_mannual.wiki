# Python: variables and methods
### How do I display what a class/function does, and its usage? 
try print(cfname.\__doc__). This will print the comments I wrote in the code header. and yes, \__doc__ is different than \__str__ is different than \__repr__ is different than help(). Plz read the inbuilt functions in python. 
### How do I list all the class variables and methods? 
use dir(\<instence_name>) "Without arguments, return the list of names in the current local scope. With an argument, attempt to return a list of valid attributes for that object." If you want stuff that is declared just by this class, do a help(\<instance_name>) 
### when do I use dir(\<var_name>) vs vars(\<var_name>)....
"dir" just returns the keys of the \__dict__, whereas "vars" returns keys and values both. <br> Also, 
Plz refer to the inbuilt python functions, we use them everywhere: https://docs.python.org/3/library/functions.html
### how do I get a class function for one of its instances/inside another class function that is named as a string / and passed inside?
Python has two ways of passing variables: by value and by pointers. Methods are passed by pointers. Hence, you can grab them by "attr" ;) https://docs.python.org/3/library/functions.html#getattr <br>
eg: c = ClassName(\<constructor_params>) #ClassName has a function "print_special"<br>
ps = getattr(c, "print_special") # alias for this function <br>
or, if you are wanting to use it inside ClassName definition, then ps = getattr(self, "print_special") <br>
Now, you can use ps(\<args>) :) 

### how do I declare/set a class variable that takes int/ any other 'pass by value' value, where I get the variable name as a string? 
Again, when you have a variable that is passed by value, getattr('variablename') gives you the value of that variable, instead of the pointer. Unfortunately, for these variables, the only way to grab them / reset them / declare them is by executing declarative statements. So, you will need to make a system call with "exec" to execute the assignment. <br>
Eg, for an iterator class, you want to load left feature vectors for training, as a variable, name = 'left_feature_vectors'. Then, inside the class, declare a method that does the following <br>
exec(f'self.{name} = getattr(functname_that_gets_features)("train","vectors")') 
### I am dealing with a method that is dynamically set as one of the class methods that I don't know which, and I do not know what input parameters it takes. how do I find out? 
use inspect. https://docs.python.org/3/library/inspect.html <br> 
If you just want the params list printed, use inspect.getargspec(method)