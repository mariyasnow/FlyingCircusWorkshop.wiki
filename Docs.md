Do you want dev users? 
This is how you get devs to use your code

Automating doc creation from comments with [sphinx](http://sphinx-doc.org/index.html)

```bash-3.2$ sphinx-quickstart
Conf.py     
----------------------------

extensions = [
    'sphinx.ext.autodoc',
]
index.rst
----------------------------
Contents:

.. toctree::
   :maxdepth: 2

.. automodule:: FlyingCircus
   :members:

bash-3.2$ make clean && make html

```