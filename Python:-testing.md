### I have a \<this> error and I have no clue what am I doing wrong. What should I do? 
1. If it's a runtime error or exception, hook up the debugger with vs code. I should have shown you how to debug using that, if not, look for the youtube videos on how to use vscode debugger. 
2. if the error is thrown before the code starts, read the error messages. If you are missing a package, make sure you are in the right virtual environment. If you are REALLY missing a package, pip (and only pip) install it. 
3. If there is a db hook error, make sure you have started the service. If you have a read-write error, make sure you have permission to access the file. 
4. Google the error, and see what comes up. Try out at least one thing based on your initial conclusion, and if you are still not able to get past it, email me with a screenshot of your error and all the prints you are getting. 

### Code runs, but it's so slow, how do I know where I can improve? 
It's time to use profilers. Write a test_function, import cProfile and cProfile.run('test_function()'). If it throws read errors, change your paths to absolute paths from relative paths. Read the log ;) 

### How do I make the code failproof? 
Loll there is no such thing as failproof code, but its a good idea to start out a test class/file along with the development. It's easy to unit test as you go. However, as you are developing and changing the core functions, make sure that you run all the test functions on that method.

### What testing modules do we use? 
we usually want to do qualitative testing, so we write our own test functions, and after that, knock yourself out with whatever you are most comfortable with!  