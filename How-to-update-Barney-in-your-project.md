- Go to your project folder

- Update barney version in your bower.json file
```
"barney": "git+http://review.buongiorno.com/frontdev/barney#0.16.0",
```
- Execute bower install
```
bower install
```
- Add new barney files to index.html file, if necessary
```
<script src="bower_components/Barney/history/history.ser.js"></script>
```
- Add new barney modules to app.js file, if necessary
```
angular.module('clipjoy', [ ..., 'barney.logger'])
```