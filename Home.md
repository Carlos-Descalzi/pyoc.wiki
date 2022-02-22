# Usage

## Referencing objects

### Simple reference

```python
class ReferencedObj:
    pass

class Sample:
    ref_obj: ReferencedObj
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
...



```

