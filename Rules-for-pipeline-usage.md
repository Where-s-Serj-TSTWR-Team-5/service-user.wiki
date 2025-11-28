<img width="560" height="392" alt="image" src="https://github.com/user-attachments/assets/138049b5-4186-4e4e-9fb2-6e7ec15339d8" />

**Master** branch should always be ready for release, thus it is prohibited to push to it.

From **master**, we branch of to **develop**, as **develop **should always be up-to date with **master **and is it's copy.

From **develop **we can branch of to new branches for developing a new feature. Before merging a new feature branch, it is required that at least 2 team members review the pull request. 

In case **master** is not working, you can branch of to **hotfix **to fix the issue and the merge back to master.

A release branch is created on a big release with the date of the release. In case something happens to master in the future, we can always go back to the last working release.
