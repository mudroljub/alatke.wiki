
## Git Workflow
Whenever you start new work:

1. create a local topic branch with naming format _your_github_id/topic_
 * example: _daronstinnett/redirect_loop_fix_
1. develop and test your topic code
1. run flake8 (pyflakes & pep8)
 * you can also add flake8 as a git pre-commit hook ([http://flake8.readthedocs.io/en/latest/vcs.html](http://flake8.readthedocs.io/en/latest/vcs.html)
1. create a pull request (see below)
1. merge your PR (see below)
1. delete your remote branch once merged

#### Creating a pull request
* All commits to master require a pull request.
* Find an engineer with domain experience to do your review
* Assign reviewer(s) to PR
* add the pr-review-me label
* Follow-up to make sure your PR is reviewed promptly - don't let your PR sit!

#### Reviewing a pull request
* Require adherence to documented coding standards
* Require fixes for potential bugs, serious performance issues, or unreasonable technical debt
* Be clear about the difference between expected changes vs suggestions
 * if a PR is not ready, set the pr label to pr-fix-it
* When you are satisfied with the PR
 * give a 👍  and/or LGTM
 * change pr label to pr-merge-it

#### Merging your pull request
* merge your PR
* verify that tests pass and deploy succeeded on stage/production (bamboo)
* delete your branch on origin