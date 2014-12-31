# Fix error: object file is empty
```sh
git fsck --full
cp -a .git .git-old
find . -type f -empty -delete
git reflog
tail -n 2 .git/logs/refs/heads/master
git show ...............
git update-ref HEAD ........
rm .git/index
git reset
git status
```
