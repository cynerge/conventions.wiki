### Master and Dev
The two main branches will be `master` and `dev` for every repository. The `master` branch will always reflect what is live in production. The `dev` branch will be used for all new feature work to branch off of, i.e. `git checkout -b ####-my_feature_branch`. PRs will be created against `dev`, and `dev` will only get merged into `master` for releases.

### Branch Naming Convention
`####-short_description_of_issue` where `####` is the issue number.

An actual branch would look like: `1523-user_avatars`

### Feature branches
This will discuss how we use branches to work on features

### Commit Messages
This will discuss standards for commit messages