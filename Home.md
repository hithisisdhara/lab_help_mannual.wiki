# Python: class variables and methods 
### How do I list all the class variables and methods? 
use dir(<instence_name>)

### how do I get a class function for one of its instances/inside another class function that is named as a string / and passed inside?
Python has two ways of passing variables: by value and by pointers. Methods are passed by pointers. Hence, you can grab them by "attr" ;) https://docs.python.org/3/library/functions.html#getattr <br>
eg: c = ClassName(<constructor params>) #ClassName has a function "print_special"<br>
ps = getattr(c, "print_special") # alias for this function <br>
or, if you are wanting to use it inside ClassName definition, then ps = getattr(self, "print_special") <br>
Now, you can use ps(<args>) :) 

