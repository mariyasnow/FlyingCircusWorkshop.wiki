File i/o
---

```python
def main():

  parser = argparse.ArgumentParser()
  parser.add_argument('file', type=argparse.FileType('r'))
  args = parser.parse_args()
```
`  with args.file as f:`
>'with' will open and close the file

```python
     print(f.readlines())

if __name__ == '__main__':
   main()
```