Where are my libraries?
---
Python 2.7: standard libraries located at - /System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7
new packages install into - lib/python2.7/site-packages or distutil

`$ pip freeze ` will show what you have installed and useful for requirements.txt file

Yolk is useful in tracking your packages
---
```
(qa)bash-3.2$ pip install yolk

(qa)bash-3.2$ yolk -l
setuptools 3.6 has no metadata
wsgiref         - 0.1.2        - active development (/System/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7)
yolk            - 0.4.3        - active
datetime, 
```

| Useful Modules | Use Case | Example |
| --- | --- | --- |
| unittest | always a good idea | unittest.main() + coverage |
| csv, json, html | parsing text | json.loads({1:2}) |
| pickle, gzip | saving/extracting data | with gzip.open('file.txt.gz', 'rb') as f: | 
| requests | webdata | f = requests.get('http://www.python.org/') |
| sphinx |  documentation from comments | $ sphinx-build -b html sourcedir builddir |
| sys os | interact with shell and dev environment | BASE_DIR = os.path.dirname(os.path.dirname(__file__)) os.path.join(BASE_DIR, [new_folder]) |
| subprocess | shell commands all day | subprocess.call("exit 1", shell=True) |
| logger | config for framework | | 
 
