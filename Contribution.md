# Contribution

Qucs project is undergoing rapid development and any kind of help is welcome.

There are a number of ways you can contribute to the project:
- Writing code: fixing bugs, proposing new features.
- Become a translator: keep the translation on your language updated.   
- Reporting bugs: little bugs always sneak in, we need people to spot them.

Please subscribe to the [mailing lists](http://sourceforge.net/p/qucs/mailman/) before posting. You have to be a subscriber to send messages (to avoid spam). Mail attachments are limited to a 50KB in size.

To contribute code changes you must become familiar with Git. Git is a version control system that helps people to keep track of the history of changes on files. The Qucs project uses both GitHub and Sourceforce as Git repositories of the source code. This Wiki is hosted on GitHub.
GitHub provides a convenient way of sending code changes between developers, this method is called a Pull-Request. New contributors are advised to become familiar with GitHub **pull request** mechanism. 

Subscribe to GitHub. With an account you can fork projects, create issues, comment on existing issues, edit the public Wikis.

### Contributing code:

To start with code contribution, the following basic workflow recommended: get a copy of the main repository and do your changes, publish the changes you want to have included in the main repository, update your copy before doing new changes.  

Make changes:
 - Clone the Qucs main repository on your computer.
 - Create a local branch and commit your changes.
 - Create a personal fork of Qucs on your GitHub account.
 - Push your local branch to your personal fork.

Publish your changes:
 - Create a pull request from your fort to the Qucs repository.

Update:
 - Update your local clone from the main repository.

### Making changes

1. Clone the main repository to your computer:

  Example:

  `$ cd ~/git`

  `$ clone https://github.com/Qucs/qucs.git`

  This will create a clone of the Qucs repository into `~/git/qucs/`.
  
  The remote repository is named `origin`. Try `$ git remote show`

2. Create a new branch for your changes.

  `$ git checkout -b my-feature-branch`

3. Make changes on your local copy:

  Edit a file, add or remove files.

4. Review the changes. Play with the commands:

  `$ git diff`

  `$ git status`

5. Prepare to commit, stage your changes.

  `$ git add [modified files]`

6. Commit your changes.

  `$ git commit`


### Publish your changes, create a pull request.

1. Log into your GitHub account and browse to the [Qucs repository](https://github.com/Qucs/qucs)

2. Press the _Fork_ button to create your fork.

3. Add your fork as an additional remote repository (replace the `[]` as preferred or needed).

  `$ git add remote [my-fork] https://github.com/[username]/qucs.git`

4. Push your branch to your fork:

  `$ git push [username] my-feature-branch`

5. Create pull request. Log into GitHub and go to your fork. Locate the newly created branch. Press the button or link _Pull Request_ on the top, besides the name of the branch. You will be given the option to review the pull request. Press the green button to _Create Pull Request_ the Qucs project will receive your changes to be reviewed by the maintainers. 

6. Followup. Your Pull Request will be accepted or a reviewer will add comments to it. In case changes are needed, keep on modifying and pushing to your branch `my-feature-branch`. The pull request will be updated automatically. Once the 

### Update.

The Qucs repository (`origin` as mentioned above) is constantly being updated. It is good practice to always get the latest `master` branch updated before branching of new work.

```
  $ cd ~/git/qucs/
  $ git pull origin master
```

## More on Git

TODO: provide tips about common ways to use git to shuffle commits around and cleanup a branch.

### Cherry-pick

### Rebase


## Rules about commits:

The single rule of Qucs is:
**Make sure your every commit is compilable**
If any commit is not compilable, the pull request will not be accepted.
Before you create the pull request, you can check your contribution by:
`git rebase -i root --exec "make"`
The root is the hash code or branch name where you start your contribution. If the rebase terminates normally, then there is no compiler error. If there are errors, please fix them.

Besides, it is strongly recommend that a commit message to follow the "50/72 rule":
That is:
* First line is 50 characters or less
* Then a blank line
* Remaining text should be wrapped at 72 characters

