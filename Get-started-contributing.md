Welcome to the SoCo project. We are really glad that you find it interesting and that you might consider contributing to it. All SoCo development is being done by volunteers in their spare time, so all contributions are most welcome. In order to make it as easy for you to contribute as possible, please read the brief instructions below.

# What to start hacking on

No matter if you have already got a subject in mind, or would like to work on one of the items that has already been requested, please consult the [code documentation](https://soco.readthedocs.org/en/latest/) to see what is already implemented and the [ToDo list](ToDo) to see what is being worked on right now. If you want to help with one of the items already in progress please contact the appropriate contributor.

If you are planning a large feature addition, please _feel free_ to [open an issue](https://github.com/SoCo/SoCo/issues) and ask for feedback on the structure you propose for this new addition. If you are planning to make significant structural changes to the existing code *please do* [open an issue](https://github.com/SoCo/SoCo/issues) and ask for feedback before you start the implementation.

# Code workflow

SoCo uses the general github workflow, which is at the core of the following procedure

## Getting the code

 1. **Fork the code**, to get your own SoCo repository to work on, on GitHub. [(Help).](https://help.github.com/articles/fork-a-repo)
 1. **Clone your code repository**, to get a local copy to you computer of you SoCo repository. [(Help).](https://help.github.com/articles/fork-a-repo)

## Implementing your changes

 1. **IMPORTANT!** Create a **named feature branch** for you work. This step will create a special branch for your new code. This will make it a lot easier to work with in the rest of the process. [(Details and help)](Get-started-contributing#feature-branches)
 1. **Make the changes** and **commit them in appropriate chunks**. **Push you changes** to your **own SoCo repository** as often as you wish. Remember to document your code on a level roughly matching the rest of the code.[(Help).](https://help.github.com/articles/fork-a-repo)
 1. Run you code through the **[pep8](http://www.python.org/dev/peps/pep-0008/) code checker** before your last commit and push. (Optional, [see below](Get-started-contributing#code-checkers))

## Submit your code for inclusion in SoCo
 1. **Make a pull request** and wait for feedback. [(Help on pull requests)](https://help.github.com/articles/using-pull-requests)[(Why feedback)](Get-started-contributing#pull-request-feedback)
 1. **Review the feedback** given on the pull request and, if necessary, implement the required changes.[(Why feedback)](Get-started-contributing#pull-request-feedback)
 1. Watch the code get pulled and **enjoy having contributed to SoCo**.

# Feature Branches

Feature branches are an incredibly useful way of compartmentalizing your work. The idea quite simply is that you create a **one new branch** in your github repository for **each item** (e.g. bugfix, refactoring or new feature) that you want to work on. *To users of older version control systems this will feel unnatural, because in those systems working with branches was so cumbersome and so much "heavy lifting", that you only made them when you had to, e.g. for different versions of the software. But in git making, shifting and merging branches is so easy and cheap (fast) to do, that we do it all the time ;).* The advantage of having a branch for each feature is, that you can easily work on different items at once. E.g. if you find a bug while implementing a large new feature and you would like to have this bug fixed right away, then you can simply start working on a bug fix in a different branch, without having it mixed with your other work.
But where feature branches are **really incredibly useful** is in the merge request and feedback phase.

# Code Checkers

# Pull Request Feedback