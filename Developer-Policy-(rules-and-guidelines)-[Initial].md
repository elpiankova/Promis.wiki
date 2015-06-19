master branch – stable version

develop branch – for merging separate issues and providing integration testing

_issue's_ branches – for developing new features

For develop new feature, we should to do:

1. Create issue in  [Promis Github Issue tracking system](https://github.com/elpiankova/Promis/issues)

2. Create new _issue's_ branch copied of Develop branch

`git checkout -b issueNUMBER_NAME`

3. Develop new feature and commit all changes to this _issue's_ branch. Push these changes to remote _issue's_ branch:

`git push origin issueNUMBER_NAME`

4. Create Pull Request    