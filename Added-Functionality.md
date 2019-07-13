# Different Search Types
#### ```searchtype='value'```:
In addition to searching via key; ****Aphid**** also supports searching instead with a value. Simply use the ```searchtype='value'``` in any command.
```python
nest = nest = {1:{2:{'the obvious key':'the hidden value'}}}

result = Aphid.search(nest, 'the hidden value', searchtype='value')
```
```python 
>>>result
('the obvious key', 'the hidden value')
```


# Subclassing
****Aphid**** is run on classes behind the scenes. Each function has its own class. For example ```Aphid.search()``` actually instantiates an instance of ```Aphid.Objects.Search()```. Each class inherits the majority of its functionality from the ```Aphid.Objects.BaseMethods```. Defined there is a preemptive ```__init__``` which assigns attributes common to each class and makes sure the right methods are put in reference based on the users call parameters.


 Unique to each method is an ```on_match``` method; each class defines their own. By subclassing the ```on_match``` method tons of functionality can be added to the call. 

####  ```on_match(self, key, value, iterable)```:
###### *Note: depending on the class making the call to ```on_match```,  ```iterable``` is either the  parent of the match or is the path to it. Both ```FindPaths()``` and ```FindClassPaths()``` pass a path as the fourth argument, while all others pass the parent iterable. This example will take a response with ISO datetags and replace each one with a datetime object. 
```python
chain = {'optionChain': [{'expiryDate': '2019-07-19T00:00:00.000000-04:00', 'description': 'BANK OF MONTREAL'},
          {'expiryDate': '2019-07-26T00:00:00.000000-04:00', 'description': 'BANK OF MONTREAL'}]}
```
```python
from Aphid.Objects import Findall
import ISO

class ReplaceDates(Findall):
    def on_match(self, key, value, iterable):
        iterable[key] = ISO.ISOtdatetime(value)

ReplaceDates(chain, 'expiryDate')
```
```python 
>>>chain
{'optionChain': [{'expiryDate': datetime.datetime(2019, 7, 19, 0, 0), 'description': 'BANK OF MONTREAL'},
 {'expiryDate': datetime.datetime(2019, 7, 26, 0, 0), 'description': 'BANK OF MONTREAL'}]}
```
            
    


