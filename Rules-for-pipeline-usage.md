<img width="560" height="392" alt="image" src="https://github.com/user-attachments/assets/138049b5-4186-4e4e-9fb2-6e7ec15339d8" />

Master branch should always be ready for release thus, it is prohibited to push to it.

From master, we branch off to develop, as develop should always be up-to date with master and is its copy.

From develop we can branch off to new branches for developing a new feature. Before merging a new feature branch, it is required that at least 2 team members review the pull request. 

In case master is not working, you can branch off to hotfix to fix the issue and then merge back to master.

A release branch is created for a big release with the date of the release. In case something happens to master in the future, we can always go back to the last working release.

-Before pushing to develop, always pull the last changes