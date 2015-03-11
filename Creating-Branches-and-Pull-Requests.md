

Create all new branches from the "master" branch, as that will be our default branch for the project.

All branches should be made in the form of ###-short-decription, where the ### is the issue ID in Jira. For example, if I was working on Issue #2, which creates Inscription Form, I would create the branch 067-inscription-form.

When creating a Pull Request, ensure to have the following information on the Pull Request:

    * Steps for testing/deploying
    * Where/How to test
    * Any other usefull information

Once a reviewer has reviewed the work, they will leave a comment either with fixes to be made, or with a funny gif that shows they are happy with the work. At this point, it is your responsibility to merge in the code, and DELETE the branch that it was on.

When your code has been merged; you can pull it from github to your local environment and push it back to pantheon.

`git checkout master && git pull origin master && git push pantheon master`
