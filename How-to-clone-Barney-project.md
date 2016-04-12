# Create a SSH Key
1. Go to [http://review.buongiorno.com/](http://review.buongiorno.com/)
2. Click *Sign in* (top-right link)
3. Click on your name 
4. Click *Settings*
5. Click *SSH Public Keys*
6. Follow instructions to generate a new SSH key

# Clone Barney
- Clone Barney project, **replacing name.surname**:
```
git clone ssh://name.surname@review.buongiorno.com:29418/frontdev/barney barney
```
- Install Node in your local machine, if not already installed [https://nodejs.org](https://nodejs.org)

- Install Bower in your local machine, if not already installed [http://bower.io/](http://bower.io/)

- Install dependencies (npm modules and bower components)
```
npm install
bower install
```
- You can develop on Barney Project now! ;)