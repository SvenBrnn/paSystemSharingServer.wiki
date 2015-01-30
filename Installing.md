# Installing
## Local
### Requirements:
* Node.js
* MongoDB

### Installation
1. clone the repo with `git clone https://github.com/SvenBrnn/paSystemSharingServer`
2. modify the file `config/env/local.js`
3. run `npm install` in the root directory of the app
4. now you can run the server with `npm start`

## Heroku
### Requirements
* Heroku Account with active credit card (you will not need to pay if you just use 1 instance and the free database)
* Heroku Toolbelt

### Initializing heroku app
1. clone the repo with `git clone https://github.com/SvenBrnn/paSystemSharingServer`
2. modify the file `config/env/heroku.js`
3. commit your changes
4. login to heroku with `heroku login`
5. create an app with `heroku apps:create pa-system-share-app` (replace "pa-system-share-app" with your app name)
6. add the database with `heroku addons:add mongolab` (you will need valid credit card in your heroku account to add addons even if they are free)
7. push your app to heroku with `git push heroku master`

After your app is build the console will show you where your app was deployed