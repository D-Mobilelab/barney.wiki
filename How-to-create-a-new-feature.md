- Checkout and pull develop branch
```
git checkout develop
git pull origin develop
```
- Create a new feature branch, **replacing newfeature**:
```
git checkout -b feature/newfeature
```
- Code!
- Add new files and commit modified files on Git
```
git add newfile.js
git commit -a -m "New feature"
```
- Push commits on feature branch
```
git push origin feature/newfeature
```
- When feature is ready, merge to develop branch
```
git checkout develop
git merge feature/newfeature
```
- Resolve possible conflicts, commit and push changes
```
git commit -a -m "Merge from feature/newfeature"
git push origin develop
```
- Delete local and remote feature branch
```
git branch -d feature/newfeature
git push origin :feature/newfeature
```

- When you are ready and you want to create a new version, read [How to create a new version](https://github.com/D-Mobilelab/barney/wiki/How-to-create-a-new-version)