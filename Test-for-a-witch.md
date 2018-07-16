Unit Tests
---
* Best practice for a reason
* Helps define the problem the code is solving
* Documents how the code should be ran
* Maintains the health of your repo
* Great way to document a fixed bug so it doesn't come up again
* Testing while you develop saves time
* so much more...

BDFL credits well tested code to enable Instagrams quick adoption of python3


[![](https://img.youtube.com/vi/zrzMhU_4m-g/hqdefault.jpg)](https://www.youtube.com/watch?v=zrzMhU_4m-g)


Let's take this class with useless comments
----

```python
class Witch:
   def __init__(self):
      ''' We have found a witch, may we burn her? '''
      self.weight = 20

   def dressed_like_one(self, fake_nose):
      ''' They dressed me up like this!'''
      if fake_nose:
         return True
      return False

   def turned_me_into_a_newt(self):
      ''' I got better.'''
      return True

   def heavier_than_a_duck(self, duck):
      ''' What also floats in water?'''
      if self.weight > duck.weight:
         return True
      return False
```

The Logic to define a witch is in the unit tests
---
1. Folder structure to make it discoverable by ```python -m unittest -v test.test_witch```
\
 Witch.py\
&nbsp;&nbsp;&nbsp;&nbsp;     **/test**\
&nbsp;&nbsp;&nbsp;&nbsp;     **__init__.py**\
&nbsp;&nbsp;&nbsp;&nbsp;     **test**_witch.py

```python
#################
# @file - test_witch.py
# @author - Mariya Snow <mariyasnow@gmail.com>
# @brief - How do we tell it's a witch?
# @usage
'''python -m unittest -v test.test_witch

test_dressed_like_one (test.test_witch.TestWitch)
should check did you dress her up like this? ... ok
test_heavier_than_a_duck (test.test_witch.TestWitch)
should check if she weights the same as a duck, she's made of wood! ... ok
test_turned_me_into_a_newt (test.test_witch.TestWitch)
should check if she turned me into a newt ... ok

----------------------------------------------------------------------
Ran 3 tests in 0.000s

OK
'''
#################
```

```python
import unittest
from Witch import Witch
```
>unittest package and module to test

```python
class MockDuck:
   def __init__(self):
      self.weight = 2
```
>Mock dependencies interface

```python      
class TestWitch(unittest.TestCase):
   def setUp(self):
      self.witch = Witch()
```
>setup class will run before each test so we can start with a clean slate
>setUpClass should be used for resource intensive connections to be done only once

```python      
   def test_dressed_like_one(self):
      ''' should check did you dress her up like this?'''
      actual = self.witch.dressed_like_one('carrot')
      expected = True
      self.assertEqual(actual, expected)
```
>'carrot' string is what this class would expect

```python         
   def test_turned_me_into_a_newt(self):
      ''' should check if she turned me into a newt'''
      actual = self.witch.turned_me_into_a_newt()
      expected = True
      self.assertEqual(actual, expected)

   def test_heavier_than_a_duck(self):
      ''' should check if she weights the same as a duck, she's made of wood!'''
      duck = MockDuck()
      actual = self.witch.heavier_than_a_duck(duck)
      expected = True
      self.assertEqual(actual, expected)
```
>a duck is so much more but the mob looks only at the weight so we can easily mock it
```python 
if __name__ == '__main__':
   unittest.main()
```
>unittests have their own main() and args