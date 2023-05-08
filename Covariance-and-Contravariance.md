# What does covariant and contravariant mean in a Python scenario?

The official description of using 'covariant' or 'contravariant' is here: https://peps.python.org/pep-0483/#covariance-and-contravariance
</br>

Given two classes:

```python
class Animal(): 
    pass

class Cat(Animal):
    pass
```

What does covariant, contravariant, and invariant mean in practice? 

## Covariance

Covariance means that something that accepts an Animal, can also accept a Cat. Covariance goes `up` the hierarchy tree. In python common covariant objects are non mutable collections, like say a 'tuple'.

```python
cat1 = Cat()
dog1 = Dog()
animals: Tuple[Animal] = (animal1, dog1)
cats: Tuple[Cat] = (cat1, cat1)
```

Since Tuple is covariant, this assignment is allowed:

```python
animals = cats
```

But this one is not:
```python
cats = animals
```

Which if you think about it, makes sense. If you were passing a tuple of animals to someone, the fact that the tuple had dogs in it wouldn't mess anything up. You'd only call methods on the base class `Animal` in that scenario. But if you were passing a tuple of cats to someone, they wouldn't expect anything in that tuple to `bark`.

## Contravariance

Contravariance is harder to understand. It goes 'down' the hierarchy tree. In python this happens for `Callable`.

```python
def eat(a: Animal):
    pass

def bark(d: Dog):
   pass
```

Suppose we had code like this:

```python

def do_action(animal: T, action: Callable[[T], None]):
    pass
```

Is this allowed?

```python
do_action(dog1, bark)
```

Intuitively it makes sense that would work, but what about this?