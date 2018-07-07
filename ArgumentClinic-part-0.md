Argparse, I’d like to have an argument
---
[ArgumentClinic](https://github.com/mariyasnow/FlyingCircusWorkshop/blob/master/ArgumentClinic.py)

[![I'd like to have an argument](https://i.ytimg.com/vi/JDXg2D9cElg/hqdefault.jpg)](https://www.youtube.com/watch?v=JDXg2D9cElg)

```python
#################
# @file - ArgumentClinic.py
# @author - Mariya Snow <mariyavsnow@gmail.com>
# @brief - Demo argparse
# @usage
'''bash-3.2$ python ArgumentClinic.py -c

Oh my back hurts, it's not a very fine day and I'm sick and tired of this office.
'''
#################
```
`import argparse`
> import argparse module to your script
```python
import random

def main():
```
   `parser = argparse.ArgumentParser(description="Argument Clinic",                                    epilog="""The sketch parodies modern consumer culture, implying
that anything can be purchased, even absurd things such as arguing,
abuse, or being hit over the head""")`
>initialize the parser
```python
   group = parser.add_mutually_exclusive_group()
   group.add_argument('-a', '--abuse', action='store_true', help= "Chapman's room [ABUSE]")
   group.add_argument('-arg', '--argument', action='store_true', help= "Cleese's room [ARGUMENT]")
   group.add_argument("-c", "--complaint", action='store_true', help="Complainer room[ COMPLAINT]")
   group.add_argument('-bh', '--being_hit_on_the_head', action='store_true', help= "being-hit-on-the-head lessons [BEING-HIT-ON-THE-HEAD]")


```
`   args = parser.parse_args()`
>extract the arguments passed to the script as a python object
