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
2. Focus on committing 1 logical change at a time.
3. Write a verbose commit message. [Detailed explanation of a good commit message](https://github.com/erlang/otp/wiki/writing-good-commit-messages)
4. Run a code style analyser on your changes. A code analyser is integrated into [PyCharm](https://www.jetbrains.com/help/pycharm/2016.1/code-inspection.html) or you can use [pyflakes](https://github.com/PyCQA/pyflakes)


An example commit message might be:

'''
Redirect user to the requested page after login

Users were being redirected to the home page after login, which is less
useful than redirecting to the page they had originally requested before
being redirected to the login form.

* Store requested path in a session variable
* Redirect to the stored location after successfully logging in the user

Solves #1020
'''