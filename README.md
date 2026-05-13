# Overview

VERY simple http server

using NodeJS and http-server

# Requirements

### NodeJS

Requires node js 20 / 22 / 24 installed.

https://nodejs.org/en/download

If you are unsure if you have nodejs installed run the following from your terminal:

```
node --version
```

If you get the response like: `command not found: node` - then you should install.

### Heroku CLI

https://devcenter.heroku.com/articles/heroku-cli

If you are unsure if you have the heroku cli, run the command:

```
heroku --version
```

If you get the response like: `command not found: heroku` -- then you should install

---



# Step by Step

## 1 - login to Heroku

https://sso.heroku.com/login

## 2 - Create a heroku app using the `New` button

Give the app a name, and write it down (you will need this shortly)

for example: `simple-static-server-nodejs`

## 3 - Clone the repository:

```
git clone git@github.com:forward-deployed-engineering-emu/simple-static-server-nodejs.git YOUR_APP_NAME
```

(replace YOUR_APP_NAME with the name of your heroku app)

ex:

```
git clone git@github.com:forward-deployed-engineering-emu/simple-static-server-nodejs.git simple-static-server-nodejs
```

## 4 - add the git:remote to your local repository

`cd` within the directory

run the following command to add your app to the git remote:

```
heroku git:remote -a YOUR_APP_NAME
```

ex:

```
heroku git:remote -a simple-static-server-nodejs
```

## 5 - Add your files to the `public` folder

Replace `index.html` and add any other files that should be brought by the server

## 6 - Test

Within the terminal run the following command.

This will open up a browser window

```
heroku local test
```

## 7 - Push to heroku

Commit all changes with the following command:

```
git commit -a -m "Update to Site with optional details"
```

push to heroku

```
git push heroku main
```

## 8 - Launch heroku

```
heroku open -a YOUR_APP_NAME
```

ex:

```
heroku open -a simple-static-server-nodejs
```


# Running without Heroku

* Clone the repository locally

(or download the release zip)

* Navigate to the folder within your terminal

(can type `cd ` (note the space) and drag the folder onto the terminal window

* Install the modules

(ex: using npm: run the command `npm install`)

* Run the script `npm run server`



# Simple One Liner

Simply navigate to the folder that has your website

`npx http-server .`

or

`npx http-server [path] [options]`

see here for more: https://github.com/http-party/http-server