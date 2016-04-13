- Checkout master branch
```
git checkout master
git pull origin master
```
- Merge develop branch to master branch
```
git merge develop
```
- Resolve possible conflicts

- Create a new version with this command:
```
grunt version
```
- If js-lint and test are successful, choose if you want a major version, a minor version or a patch (read before [http://semver.org/](http://semver.org/))
```
? Current: 1.1.0 - Choose a new version for Barney: (Use arrow keys)
❯ No new version 
  Major Version (2.0.0) 
  Minor Version (1.2.0) 
  Patch (1.1.1)
```
- Describe the features of this new version, seperating them with semicolons
```
? Features for version 1.1.0 (use ";" to separate features): ()
```
- Commit and push *CHANGELOG* and *bower.json*
```
git commit -a -m "New feature"
git push origin master
```
- Create a new git tag with new version name
```
git tag 2.0.0
```
- Push your tag
```
git push --tags origin
```
- Push new documentation
```
git subtree push --prefix docs origin gh-pages
```