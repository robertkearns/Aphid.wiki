# Subclassing
****Aphid**** is run on classes behind the scenes. Each function has its own class. For example ```Aphid.search()``` Actually instantiates an instance of ```Aphid.Objects.Search()```. Each class inherits the majority of its functionality from the ```Aphid.Objects.BaseMethods```. Defined there is a preemptive ```__init__``` which assigns attributes common to each class and makes sure the right methods are put in reference based on the users call parameters.


 Unique to each method is an ```on_match``` method; each class defines their own. By subclassing the ```on_match``` method tons of functionality can be added to the call. 

####  ```on_match(self, key, value, iterable)```:
###### *Note: depending on the class making the call to ```on_match```,  ```iterable``` is either the  parent of the match or is the path to it. Both ```FindPaths()``` and ```FindClassPaths``` pass a path as the fourth argument, while all others pass the parent iterable.
