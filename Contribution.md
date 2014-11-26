## Contribution

Qucs project is now undergoing rapid development and any kind of help is welcome.

### Step of contributing:
1. Fork Qucs into your github.
2. Create branch:
`git checkout -b feature-branch`
3. Make your change:
```
//edit something
git add 
git commit
```
4. Push your branch to remote:
`git push origin feature-branch`
5. Create Pull Request:

### Rule about your commit:
The single rule of Qucs is:
<b>Make sure your every commit is compilable</b>
If any commit is not compilable, the pull request will not be accepted.
Before you create the pull request, you can check your contribution by:
`git rebase -i root --exec "make"`
The root is the hash code or branch name where you start your contribution. If the rebase terminates normally, then there is no compile error. If any, please fix them.

Besides, it's not forced but we strongly recommend your commit message follow the "50/72 rule":
That is:
* First line is 50 characters or less
* Then a blank line
* Remaining text should be wrapped at 72 characters

