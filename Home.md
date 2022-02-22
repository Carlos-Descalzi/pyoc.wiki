# Usage

## Creating context
```python
from pyoc import Context

ctx = Context()
ctx.add(Class1) # Adds a class
ctx.add(Class2, singleton=True) # Will return always the same instance
ctx.add_object(Class3()) # register an instance instead of a type.
ctx.add(Class4, name='class_4') # Set a name to a given type, can be later used in mappings
ctx.add_factory(
    lambda x: x == Class5, # the type selector
    callable_factory # factories are callables. 
)
ctx.add(Class6, factory=lambda t,c: Class6()) # Adds a factory by the provided type.
...
ctx.build()

obj = ctx.get(Class1) # Returns an instance of Class1
obj = ctx.get('class_4') # Returns an instance of a class named 'class_4'
obj = ctx.get(Class5) # Returns the object created by a factory

objs = ctx.get_all_by_type(Class1) # Returns all objects of type Class1 including subclasses

```

## Referencing objects

### Simple reference

```python
class ReferencedObj:
    def do_something(self):
        print('hello')

class Sample:
    ref_obj: ReferencedObj


obj = ctx.get(Sample)
obj.ref_obj.do_something()

```

### Reference list
In this case, all objects of the expected type will be set in a list, including subclasses

```python
from typing import List

class Subtype1(ReferencedObj):
    pass
class Subtype2(ReferencedObj):
    pass

class Sample:
    ref_objs: List[ReferencedObj]
```

### Reference mapping
Here all named objects of a given type will be injected into the consumer object

```python
from typing import Mapping

class Subtype1(ReferencedObj):
    pass
class Subtype2(ReferencedObj):
    pass


class Sample:
    # Here will be injected instances of subclasses of ReferencedObj
    # identified by their names.
    ref_objs: Mapping[str, ReferencedObj]

ctx.add(Subtype1, name='obj_1')
ctx.add(Subtype2, name='obj_2')
ctx.add(Sample)

sample = ctx.get(Sample)
sample.ref_objs['obj_1'].do_something()
...



```

