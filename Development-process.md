# Code Review 

[What is code review?](https://help.github.com/articles/about-pull-request-reviews/)

Any changes submitted to the master branch will go through code review. Here are the steps to code review.

1. Each code change are submitted as a pull request.
2. The pull request should be review by at least 2 people.
3. The 2 members will sign off to the pull request.
4. The admin of the master branch will merge the pull request.

Member :
* @jcohenadad
    * @? & @?
* @charleygros
    * @? & @?
* @SaraDupont
    * @? & @?
* @benjamindeleener
    * @? & @?
* @poquirion
    * @? & @?
* @slevyrosetti
    * @? & @?
* @peristeri
    * @benjamindeleener & @charleygros


# Before submitting a pull request

Here are some tips to help the review go smoothly and quickly.

1. Keep it short. Keep the changes less then 50 lines.
2. Focus on what the change should be. Example: Submit a separate pull request for a bug fix, creating a function, creating a command line.
3. Write a verbose commit message. Explain the motivation/problem and design decision. Don't write how you solved the problem, the code should do that. Also include the issue number you are resolving. Example: `Solves #1012`
4. Run a code style analyser on your changes. A code analyser is integrated into [PyCharm](https://www.jetbrains.com/help/pycharm/2016.1/code-inspection.html) or you can use [pyflakes](https://github.com/PyCQA/pyflakes)