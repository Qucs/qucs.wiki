# Contributing to Qucs

The Qucs project is undergoing rapid development and any kind of help is welcome.

There are a number of ways you can contribute to the project:
- Writing code: fixing bugs, proposing new features.
- Become a translator: keep the translation on your language updated.   
- Helping to Resolve Existing Issues: Verifying existing Bug Reports and testing patches
- Reporting bugs: little bugs always sneak in, we need people to spot them.

Please subscribe to the [mailing lists](http://sourceforge.net/p/qucs/mailman/) before posting. You have to be a subscriber to send messages (to avoid spam). Mail attachments are limited to a 50KB in size.

To contribute code changes you must become familiar with Git. Git is a version control system that helps people to keep track of the history of changes on files. The Qucs project uses both GitHub and Sourceforce as Git repositories of the source code. This Wiki is hosted on GitHub.  
GitHub provides a convenient way of sending code changes between developers, this method is called a Pull-Request. New contributors are advised to read the GitHub guid [Contributing to a Project] (https://guides.github.com/activities/contributing-to-open-source/#contributing) and become familiar with the GitHub **pull request** mechanism. 

Subscribe to GitHub. With an account you can fork projects, create issues, comment on existing issues, edit the public Wikis.

## Contributing code:

**IMPORTANT**: By submitting your contribution, you agree to license your code under the [GPLv2+] (https://www.gnu.org/licenses/old-licenses/gpl-2.0.txt) license used by Qucs

Please ask first on the [qucs-devel mailing list] (https://sourceforge.net/p/qucs/mailman/qucs-devel/) before embarking on any significant pull request (e.g. implementing new features, refactoring code), otherwise you risk spending a lot of time working on something that the project developers might not want to merge into the project.

If you would like to work on a currently un-assigned GitHub issue, feel free to grab it and ask any clarifying questions needed commenting on that issue. If there is an issue you'd like to work on that's assigned and stagnant, please ping the assignee and finally [qucs-devel] (https://sourceforge.net/p/qucs/mailman/qucs-devel/). before taking over ownership for the issue.

If you are new to GitHub, see below for a detailed typical Workflow.

To submit your contribution please send a GitHub Pull Request with a clear list of what you've done. Please thoroughly test your changes before submitting; that means not only checking that your modifications fix the bug or enable the new feature you were targeting but also that no side effects or additional bugs were introduced.  
If you made changes to the Qucs simulator (`qucsator`) in `qucs-core` make sure that [the test suite in (`qucs-test`)] (https://github.com/Qucs/qucs-test) still runs without errors.
GUI


### Workflow
To start with code contribution, the following basic workflow is recommended: get a copy of the main repository and do your changes, publish the changes you want to have included in the main repository, update your copy before doing new changes.  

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

To start making changes to the code, you will need to have a copy of it on your computer.
This can be done by cloning the main repository directly or cloning your *fork* created on GitHub.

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

  Please see below for general [Rules about commits] (#rules-about-commits).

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

Please make sure that **every commit is compilable**; if any commit is not compilable, the entire pull request will not be accepted.  
Before you create the pull request, you can check your contribution using:  
`git rebase -i root --exec "make"`  
The root is the hash code or branch name where you start your contribution. If the rebase terminates normally, then there is no compiler error. If there are errors, please fix them.

Besides, it is strongly recommend that a commit message follows the "50/72 rule":
* First line should be 50 characters or less
* Then a blank line
* Remaining text should be wrapped at 72 characters

One-line messages are fine for small changes.

## Coding conventions
At present we **do not** have a fixed Coding Convention to be followed.

While we recognize that it will be good to have a uniform coding style, currently (June, 2015) our focus is **not** on this topic. Please refrain from altering the coding style of any section you did not have to modify anyway to fix a bug or add an agreed feature. This includes also altering newlines and spaces around. When adding new code, try to comply with the style of the surrounding code or - if you really can't stand it - use your own. Eventually, we *will* have code conventions and all the code will be reformatted, one day.

To quote from [opengovernment] (https://github.com/opengovernment/opengovernment/blob/master/CONTRIBUTING.md):  
> Consider the people who will read your code, and make it look nice for them. It's sort of like driving a car: Perhaps you love doing donuts when you're alone, but with passengers the goal is to make the ride as smooth as possible.
