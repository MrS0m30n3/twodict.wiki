# TwoWayOrderedDict

TwoWayOrderedDict it's a custom dictionary in which you can get the **key:value** relationship but  
you can also get the **value:key** relationship. It also remembers the order in which the items were inserted and  
supports almost all the features of the build-in [dict](https://docs.python.org/2/library/stdtypes.html#dict).
***
_class_ **TwoWayOrderedDict**(_\*\*kwargs_)  
_class_ **TwoWayOrderedDict**(_iterable, \*\*kwargs_)  
_class_ **TwoWayOrderedDict**(_mapping, \*\*kwargs_)

Return an instance of a dict subclass, supporting the usual dict methods. A TwoWayOrderedDict is a dict that supports only **one-to-one** relationships which means that each key can map only to one single value and each value can map only to one single key. It also remembers the order in which the keys were inserted. If a new entry overwrites an existing entry, the original insertion position is left unchanged. Deleting an entry and reinserting it will move it to the end.

### Note
The TwoWayOrderedDict constructor and update() method both accept keyword arguments, but their order is lost because Python’s function call semantics pass-in keyword arguments using a regular unordered dictionary.

**[Unordered Examples]**
```python
>>>d = TwoWayOrderedDict(a=1, b=2, c=3)
TwoWayOrderedDict([('a', 1), ('c', 3), ('b', 2)])

>>>d = TwoWayOrderedDict({'a': 1, 'b': 2, 'c': 3})
TwoWayOrderedDict([('a', 1), ('c', 3), ('b', 2)])
```

**[Ordered Examples]**
```python
>>>d = TwoWayOrderedDict([('a', 1), ('b', 2), ('c', 3)])
TwoWayOrderedDict([('a', 1), ('b', 2), ('c', 3)])

>>>d = TwoWayOrderedDict(zip(['a', 'b', 'c'], [1, 2, 3]))
TwoWayOrderedDict([('a', 1), ('b', 2), ('c', 3)])
```

**d[key]**  
Return the value of d with key='key'. Raises a KeyError if key is not in the map.

```python
>>>d['a']
1
```

**d[value]**  
Return the key of d with value='value'. Raises a KeyError if value is not in the map.

```python
>>>d[1]
'a'
```

**del d[key]**  
Remove d[key] from d. Raises a KeyError if key is not in the map.

```python
>>> del d['a']
TwoWayOrderedDict([('b', 2), ('c', 3)])
```

**del d[value]**  
Remove d[value] from d. Raises a KeyError if value is not in the map.

```python
>>> del d[1]
TwoWayOrderedDict([('b', 2), ('c', 3)])
```

**key in d**  
Return True if d has a key='key' else False.

```python
>>> 'a' in d
True
```

**value in d**  
Return True if d has a value='value' else False.

```python
>>> 1 in d
True
```

**get(**_key[, default]_**)**  
Return the value for key if key is in the dictionary else default. If default is not given, it defaults to None, so that this method never raises a KeyError.

```python
>>> d.get('a')
1
```

**get(**_value[, default]_**)**  
Return the key for value if value is in the dictionary else default. If default is not given, it defaults to None, so that this method never raises a KeyError.

```python
>>> d.get(1)
'a'
```

**items()**  
Return a list with all the (key, value) pairs.

```python
>>> d.items()
[('a', 1), ('b', 2), ('c', 3)]
```

**keys()**  
Return a list with all the 'real' keys of the dictionary.

```python
>>> d.keys()
['a', 'b', 'c']
```

**values()**  
Return a list with all the 'real' values of the dictionary.

```python
>>> d.values()
[1, 2, 3]
```

**iteritems()**  
Return an iterator over the dictionary’s (key, value) AND (value, key) pairs unlike items() method which returns a list with only the (key, value) pairs.

```python
>>> for i in d.iteritems(): print i
('a', 1)
(1, 'a')
(2, 'b')
('b', 2)
('c', 3)
(3, 'c')
```

**iterkeys()**  
Return an iterator over ALL the dictionary’s keys unlike keys() method which returns a list with only the 'real' keys.

```python
>>> for i in d.iterkeys(): print i
a
1
2
b
c
3
```

**itervalues()**  
Return an iterator over ALL the dictionary’s values unlike values() method which returns a list with only the 'real' values.

```python
>>> for i in d.itervalues(): print i
1
a
b
2
3
c
```

**pop(**_key[, default]_**)**  
If key is in the dictionary, remove it and return its value else return default. If default is not given and key is not in the dictionary, a KeyError is raised.

```python
>>> d.pop('a')
1
```

**pop(**_value[, default]_**)**  
If value is in the dictionary, remove it and return its key else return default. If default is not given and value is not in the dictionary, a KeyError is raised.

```python
>>> d.pop(1)
'a'
```

**popitem(**_last=True_**)**  
The popitem() method for ordered dictionaries returns and removes a (key, value) pair. In TwoWayOrderedDict the pairs are returned in LIFO order if last is True or FIFO order if False.

```python
>>> d.popitem()
('c', 3)

>>> d.popitem(False)
('a', 1)
```

**setdefault(**_key[, default]_**)**  
If key is in the dictionary return its value. If not, insert key with a value of default and return default. default defaults to None.

```python
>>> d.setdefault('a')
1
```

**setdefault(**_value[, default]_**)**  
If value is in the dictionary return its key. If not, insert key='value' with a value of default and return default. default defaults to None.

```python
>>> d.setdefault(1)
'a'

>>> d.setdefault(4, 'd')
'd'
TwoWayOrderedDict([('a', 1), ('b', 2), ('c', 3), (4, 'd')])
```

**viewitems()**  
Return a new view of the dictionary’s items (key, value) AND (value, key) pairs.

**viewkeys()**  
Return a new view of the dictionary which contains ALL the keys.

**viewvalues()**  
Return a new view of the dictionary which contains ALL the values.

**reversed(**TwoWayOrderedDict**)**  
Return a generator with all the (key, value) pairs in reversed order.

**fromkeys(**_seq[, value]_**)**  
fromkeys() method does not work the same way as the dict fromkeys() because in the TwoWayOrderedDict
each new item in the seq has the same value with the previous one. That means that the previous value will
be overwritten because TwoWayOrderedDict supports only one-to-one relationships.

```python
>>> a = TwoWayOrderedDict.fromkeys(['a', 'b', 'c'], 1)
>>> a
# ('c', 1) overwrites ('b', 1) which overwrites ('a', 1)
TwoWayOrderedDict([('c', 1)])
```