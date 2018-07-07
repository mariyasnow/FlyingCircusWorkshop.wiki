```
bash-3.2$ git init
Initialized empty Git repository in /flying_circus/.git/
bash-3.2$ git add README.md FlyingCircus.py
```
> commit messages should be linked to issues or tickets or at the very list be a witty comment!
```
bash-3.2$ git commit -m 'Bring out your dead'

[master (root-commit) 03e9a5e] Bring out your dead
 2 files changed, 62 insertions(+)
 create mode 100644 FlyingCircus.py
 create mode 100644 README.md

bash-3.2$ git remote add origin git@github.com:mariyasnow/flying_circus.git
bash-3.2$ git push -u origin master
Counting objects: 5, done.
Delta compression using up to 8 threads.
```