#Releasing

Releasing Pine is configured with git flow, scripts and great project [Github changelog generator](https://github.com/skywinder/github-changelog-generator). For that purposes I suggest configuring [[git flow | git-flow-setup]] and [[changelog-generating | changelog-scripts]] scripts first.

##Steps
1. `git flow release start {version}` (version format v{major}.{minor}.{patch})
2. Close all related issues and mark them as fixed. See [[Managing isses with labels | issues-labels]]
3. `./prepare-version.sh` (version is taken from git flow branch naming)
4. `git add .`
5. `git commit -m 'Bumped version'`
6. `git flow release finish`
7. `git push origin develop`
8. `git push origin master`
9. `git push origin --tags`