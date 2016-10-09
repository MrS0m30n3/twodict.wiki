# TwoWayOrderedDict

TwoWayOrderedDict it's a custom dictionary in which you can get the **key:value** relationship but you can also get the **value:key** relationship. It also remembers the order in which the items were inserted and supports almost all the features of the build-in [dict](https://docs.python.org/2/library/stdtypes.html#dict).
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

**len(d)**  
Return the number of items in the dictionary d.

**d[**_key_ | _value_**]**  
Return the corresponding key-value based on the given input. Raises a KeyError if key-value is not in the map.

```python
>>>d['a']
1

>>>d[1]
'a'
```

**d[**_key_ | _value_**] = somevalue**  
Set d[key | value] to somevalue.

```python
>>>d['a'] = 5
TwoWayOrderedDict([('a', 5), ('b', 2), ('c', 3)])

>>>d[1] = 4
TwoWayOrderedDict([('b', 2), ('c', 3), (1, 4)])
```

**del d[**_key_ | _value_**]**  
Remove d[key | value] from d. Raises a KeyError if key-value is not in the map.

```python
>>> del d['a']
TwoWayOrderedDict([('b', 2), ('c', 3)])

>>> del d[1]
TwoWayOrderedDict([('b', 2), ('c', 3)])
```

_key_ | _value_ **in d**  
Return True if key-value in d else False.

```python
>>> 'a' in d
True

>>> 1 in d
True
```

**clear()**  
Remove all items from the dictionary.

**copy()**  
Return a shallow copy of the dictionary.

**get(**_key_ | _value_[, default]**)**  
Return the corresponding key-value based on the given input. If the given input does not exist in the map return default. If default is not given, it defaults to None, so that this method never raises a KeyError.

```python
>>> d.get('a')
1

>>> d.get(1)
'a'
```

**items()**  
Return a new view of the dictionary’s items ((key, value) pairs).

```python
>>> d.items()
dict_items([('a', 1), ('b', 2), ('c', 3)])
```

**keys()**  
Return a new view of the dictionary’s keys.

```python
>>> d.keys()
dict_keys(['a', 'b', 'c'])
```

**values()**  
Return a new view of the dictionary’s values.

```python
>>> d.values()
dict_values([1, 2, 3])
```

**pop(**_key_ | _value_[, default]**)**  
Remove and return the corresponding key-value based on the given input. If the given input does not exist in the map return default. If default is not given and the given input does not exist, a KeyError is raised.

```python
>>> d.pop('a')
1

>>> d.pop(1)
'a'
```

**popitem(**_last=True_**)**  
Remove and return a (key, value) pair. In TwoWayOrderedDict the pairs are returned in LIFO order if last is True or FIFO order if False.

```python
>>> d.popitem()
('c', 3)

>>> d.popitem(last=False)
('a', 1)
```

**setdefault(**_key_ | _value_[, default]**)**  
Return the corresponding key-value based on the given input. If the given input does not exist in the map insert a new entry with a value of default and return default. default defaults to None.

```python
>>> d.setdefault('a')
1

>>> d.setdefault(1)
'a'

>>> d.setdefault('d', 4)
TwoWayOrderedDict([('a', 1), ('b', 2), ('c', 3), ('d', 4)])
```

**update([**_other_**])**  
Update the dictionary with the key-value pairs from other, overwriting existing keys. Return None.

update() accepts either another dictionary object or an iterable of key-value pairs (as tuples or other iterables of length two). If keyword arguments are specified, the dictionary is then updated with those key-value pairs.

```python
>>>d.update(a=10, b=20)
TwoWayOrderedDict([('a', 10), ('b', 20), ('c', 3)])
```

**reversed(d)**  
Return a generator with all the keys in reversed order.

***

_classmethod_ **fromkeys(**_seq_[, value]**)**  
fromkeys() method does not work the same way as the dict fromkeys(), because in the TwoWayOrderedDict
each new item in the seq has the same value with the previous one. That means that the previous value will
be overwritten because TwoWayOrderedDict supports only one-to-one relationships.

```python
>>> a = TwoWayOrderedDict.fromkeys(['a', 'b', 'c'], 1)
>>> a
# ('c', 1) overwrites ('b', 1) which overwrites ('a', 1)
TwoWayOrderedDict([('c', 1)])
```

## Further notes

- All the iter\*, view\* methods (Python 2.\*) raise **NotImplementedError** exception. Use the equivalent **items**, **keys**, **values** methods.

- In TwoWayOrderedDict, both the _keys_ **AND** the _values_ must be [hashable](https://docs.python.org/2/glossary.html#term-hashable).