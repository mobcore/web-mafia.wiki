This is a file of will contain all the tools we are using for this project.

1. The MEAN stack (mongodb, express, angular, nodejs). The lobby and game room should use angular to make single page applications.

1. [travis-ci](https://travis-ci.org/) for continuous integration.

1. [Mocha](http://mochajs.org/) for testing.

1. [Stylus](https://learnboost.github.io/stylus/) or [Less](http://lesscss.org/) for CSS. To be determined.

1. [Handlebars](http://handlebarsjs.com/) for semantic templates.

1. [Gitter](https://gitter.im/) for our chatroom.

1. [Gulp](http://gulpjs.com/) for our build system.

1. [Docker](https://www.docker.com/). I don't know much about.

1. [Jshint](http://jshint.com/). I don't know much about this either.

For the full list of npm and bower packages used for this web application visit [NPM and Bower Packages Used](https://github.com/mobcore/web-mafia/wiki/NPM-Packages-Used).

Below are all the npm packages used in the mafia code as well as a description of what each of them do. You can find the full documentation on each of these packages on https://www.npmjs.com/.

1. [express](#express)
1. [morgan](#morgan)
1. [body-parser](#installation)
1. [cookie-parser](#cookie-parser)
1. [serve-favicon](#serve-favicon)
1. [debug](#debug)
1. [ejs](ejs)
1. [passport](#passport)
1. [passport-local](#passport-local)
1. [bcrypt-nodejs](#bcrypt-nodejs)
1. [connect-flash](#connect-flash)
1. [express-session](#express-session)
1. [mongoose](#mongoose)
1. [bluebird](#bluebird)
1. [socket.io](#socket.io)

# express
express is the framework we chose to use. For more information about express visit http://expressjs.com/.
# morgan
morgan is a logger. It logs all HTTP requests a client makes.
# body-parser
body-parser parses HTML forms. If there is a sign in form or sign up form, the body-parser will parse the information in the request for us.
# cookie-parser
cookie-parser reads the cookie. We need to read the cookie to keep a user logged in.
# serve-favicon
serve-favicon allows the icon to be saved when someone bookmarks the page.
# debug
debug debugs for us. I don't know how to use it.
# ejs
ejs is the view engine. It allows express to properly render an HTML page with CSS.
# passport
passport handles authentication for login.
# passport-local
passport-local is a strategy for authorization. You sign up/login locally, as opposed to passport-facebook where you sign up with facebook and login with facebook.
# bcrypt-nodejs
bcrpyt-nodejs encrypts the password before it saves it in a database. It handles decryption as well.
# connect-flash
connect-flash allows flash messages on our page. Ex. During sign up, if the user already exists, it will flash a message user already exists.
# express-session
express-session keeps a user logged in. They are logged in the a session.
# mongoose
mongoose uses the MongoDB. It will be how we read and write from our NoSQL Mongo Database.
# bluebird
bluebird is a way to use promises over callbacks.
# socket.io
socket.io is a way of broadcasting messages to all clients.