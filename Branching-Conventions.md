## Types of Branches used in the Project

1. main
2. release
3. feature
4. bug
5. enhancement
6. documentation

## main branch

Following are the features of the `main` branch:

1. It is the default branch of this project.
2. It is locked. We cannot push directly to this branch. Other branches can be merged with this after successful PR review.
3. Development server is hooked up to this branch. Any merge will deploy changes to the development server.
4. Any branch which is merged with this branch has to be updated with the base (`main`) branch.
5. Any branch which is merged with this branch has to pass the required CI checks in Action workflows.

## release branch

Following are the features of the `release` branch:

1. This branch is also locked. We cannot push directly to this branch.
2. Pull requests can be made only from the `main` branch.
3. Production server is hooked up to this branch. So, any merge will deploy changes to the production server.

## feature branches

Following are the features of feature branches:

1. Feature branches should be named "**feat/{issue_number}/{branch_name}**".
2. If a new feature (functionality) is proposed, then we will use this tag.

## bug branches

Following are the features of bug branches:

1. Bug branches should be named "**bug/{issue_number}/{branch_name}**".
2. If a problem with some existing feature has been detected, then we will use this tag.

## enhancement branches

Following are the features of enhancement branches:

1. Enhancement branches should be named "**enhance/{issue_number}/{branch_name}**".
2. If some improvement to some existing feature is to be made, then we will use this tag.

## documentation branches

Following are the features of documentation branches:

1. Documentation branches should be named "**doc/{issue_number}/{branch_name}**".

## Additional conventions

Additionally, these conventions apply to *feature*, *bug*, *enhancement*, and *documentation* branches:

1. All requests will be submitted through GitHub Issues.
2. A corresponding priority should be set in GitHub Projects.
3. All branches should be merged into the `main` branch with a PR.
4. Branches to be merged should pass the workflows in GitHub Actions and should be passed by PR reviewers.
5. Commit messages should follow the convention "**[{issue_number}] {commit_message}**".
