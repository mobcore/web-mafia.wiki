1. [Introduction](#introduction)
2. [Installation](#installation)
3. [Node Package Manager](#node-package-manager)
4. [Callbacks](#callbacks)
5. [Frameworks](#frameworks)
6. [From-File-to-File](#from-file-to-file)
7. [Practice](#practice)
8. [Credits](#credits)

# Introduction

NodeJS is a fairly new language with its initial release in 2009. Despite being recent, the community blew up as it is one of the most popular server side languages today. 

Here are two reason why:

1. NodeJS applications are written in javascript. It is built using the same open sourced [V8 JavaScript Engine](https://developers.google.com/v8/) used by Google Chrome. Since the client side already uses javascript, people like the consistency of having javascript on the server side as well. This also makes debugging in Chrome easier. 

2. NodeJS has a single-threaded event loop and uses asynchronous processing. That means only one thread handles all the requests and responses while the other threads take care of the CPU heavy work [as shown here](http://i.stack.imgur.com/BTm1H.png). Since all the events are handled by a single loop, we do not have to worry about multi-threaded synchronizing and locking.

# Installation

If you haven't already, go ahead and [install NodeJS](https://nodejs.org/) to your computer. After installing NodeJS you should have node and npm command line tools installed as well.

```bash
which node
/usr/local/bin/node
which npm
/usr/local/bin/npm
```

To run your code:

```bash
node <entry file>
```
So if your entry file is app.js:

```bash
node app.js
```

# Node Package Manager

NPM is the [Node Package Manager](https://www.npmjs.com/). It contains a large amount of community written packages or modules that you can use for your code. An example of a package is [passport](https://www.npmjs.com/package/passport) which helps you define strategies for logging in and signing up for your site. Another example is [bcrypt](https://www.npmjs.com/package/bcrypt) which encrypts a password for you before you save it in a database.

Package.json is a file that contains metadata about your application or code. An example of a Package.json file is: 
```Package.json
{
  "name": "basic-express-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node app.js"
  },
  "dependencies": {
    "body-parser": "~1.12.4",
    "cookie-parser": "~1.3.5",
    "debug": "~2.2.0",
    "express": "~4.12.4",
    "jade": "~1.9.2",
    "morgan": "~1.5.3",
    "serve-favicon": "~2.2.1"
  }
}
```
This file contains the name of the application, the version, a script, and the dependencies.

The script says:

```bash
npm start
```
will execute

```bash
node app.js
```

The dependencies are packages from the [Node Package Manager](https://www.npmjs.com/). To install the dependencies for the application if they are not already installed in the current directory:
```bash
npm install
```
After installation, the modules should be saved in a folder called node_modules.

To install a package globally add the option -g:

```bash
npm install <package name> -g
```

A reason to install a package globally is to use the command line tools for that package.

For example:

```bash
npm install nodemon -g
```

The package [nodemon](https://www.npmjs.com/package/nodemon) stands for node monitor.

```bash
nodemon app.js
```

If you use nodemon to run your code, every time you make a change in your code, it will automatically restart so you don't have to constantly reboot your application. Alternatives to nodemon are [supervisor](https://www.npmjs.com/package/supervisor) and [pm2](https://www.npmjs.com/package/pm2).

For more about the Package.json file [click here](http://browsenpm.org/package.json#devDependency.vows).

# Callbacks

It is important to know what a [callback](https://en.wikipedia.org/wiki/Callback_(computer_programming)) is to work with NodeJS. It is basically passing a function to a function. 

This is a callback:

```
app.get('/', function(req, res, next) {

    //This is inside the callback

    res.render('index');
    return next();
});
```

How this works is that the event loop listens for events that happen at '/'. If a request is made, it then passes the function for it to be executed. In NodeJS the callbacks are asynchronous and non-blocking. That means while the function is being executed, the event loop will continue looping and listening for other requests. In the above code, the parameters are req (request), res (response), next. Typically, req contains all the information in the request. The code executes and adds a response to res. When it is done it will return next(). When not specified, the code will return next() once it finishes executing the code.

# Frameworks

To work efficiently with NodeJS, we require a framework. 

These are probably the three most popular frameworks:

- [Express.js](https://www.npmjs.com/package/express)
- [Hapi.js](https://www.npmjs.com/package/hapi)
- [Sails.js](https://www.npmjs.com/package/sails)

The framework handles four major tasks:
#### 1. [Model, View, Controller (MVC)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) 

This image should help describe MVC. The framework helps you separate your files into folders with meaning. 

![MVC wikipedia](https://upload.wikimedia.org/wikipedia/commons/a/a0/MVC-Process.svg)

_This image was copied from wikipedia.org_

#### 2. [Representational State Transfer (REST)](https://en.wikipedia.org/wiki/Representational_state_transfer) 

A rest [API](https://en.wikipedia.org/wiki/Application_programming_interface) does the following: Create, Receive, Update, and Delete (CRUD). In HTTP requests, it is GET, POST, PUT, DELETE. Examples of HTTP requests: When you load a website you send a GET request to the server, and the server returns you the website. When you click sign up on a website you send a POST request to the server, and the server saves your information to their database.

```NodeJS
//GET homepage
app.get('/', function(req, res) {
    res.render('index');
});

//POST sign up form
app.post('/signup', function(req, res) {
    var user = req.body.username;
    var pass = req.body.password; 
    //...
});	
```

#### 3. [Routes](https://en.wikipedia.org/wiki/Semantic_URL)

An example of routes: Facebook has /messages as a route for message i.e. https://www.facebook.com/messages/ and /events as a route for events i.e. https://www.facebook.com/events/. For Express.js' tutorial on routes [click here](http://expressjs.com/starter/basic-routing.html) and for Hapi.js' tutorial on routes [click here](http://hapijs.com/tutorials/routing).

```NodeJS
// GET messages page
app.get('/messages', function(req, res) {
    res.render('messages');
});

// GET events page
app.get('/events', function(req, res) {
    res.render('events');
});
```

#### 4. [Middleware](https://en.wikipedia.org/wiki/Middleware)

A framework is a series of middleware call. You can think of middleware as a pipeline for your HTTP request. Once you receive an HTTP request, the framework takes that HTTP request and sends it down the pipeline to process it. Each middleware is a piece of code that can read or write to the HTTP request and HTTP response. Once it is done with its purpose, it will return next() so the next middleware can process it.

![middleware](http://www.programering.com/images/remote/ZnJvbT1jbmJsb2dzJnVybD1jbWJ3NVNOeFVET3hZek56TURPMVFUTXpFekx4QVROeEFqTXZJek00TURNMzh5WnZ4bVl2MDJiajV5WnZ4bVkwbG1iajV5Y2xkV1l0bDJMdm9EYzBSSGE.jpg)

_This image was found on google.com image search_

Middleware can happen before your code and after your code.

When you write the code:

```NodeJS
//GET homepage
app.get('/', function(req, res) {
    res.render('index');
});
```

Before your code is reached the request and response could already be modified by previous middleware. After your code is finished, it could also be piped to other middleware that will modify the request and response some more.

This is an example of initializing Express with middleware:

```NodeJS
//Requiring node modules
var express = require('express');
var morgan = require('morgan');
var bodyParser = require('body-parser');
var cookieParser = require('cookie-parser');
var app = express();

//Setting up express
app.use(morgan('dev'));
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));
app.use(cookieParser());
```

[morgan](https://www.npmjs.com/package/morgan) is a middleware that logs all HTTP requests to the console.

[bodyParser](https://www.npmjs.com/package/body-parser) is a middleware that get information from HTML forms.

[cookieParser](https://www.npmjs.com/package/cookie-parser) is a middleware that reads cookies.

There are a lot of other middleware you can add to your framework. Find the ones that are suitable for your application!

# From-File-to-File

To use a downloaded package in your code:

```NodeJS
var express = require('express');
```

Your node modules are [singletons](https://en.wikipedia.org/wiki/Singleton_pattern). That means there is only one. 

For example if you initialize the express app in one file:

```NodeJS
//Requiring node modules
var express = require('express');
var logger = require('morgan');
var bodyParser = require('body-parser');
var cookieParser = require('cookie-parser');
var app = express();

//Setting up express
app.use(logger('dev'));
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));
app.use(cookieParser());
```

In another file, if you:

```NodeJS
var express = require('express');
```

You will have acquired the same express app with the same initializations.

To use functions from another file, you do the same:

```NodeJS
var routes = require('./routes/index');
```

Now in the other file:

```NodeJS
var express = require('express');
var app = express();

module.exports = {
  app.get('/', function(req, res) {
    res.render('index');
  });
}
```

Require acquires everything assigned to modules.exports.

To pass objects down to the other file:

```NodeJS
var routes = require('./routes/index')(app);
```

Now in the other file:

```NodeJS
module.exports = function(app){
  app.get('/', function(req, res) {
    res.render('index');
  });
}
```
You can use the object passed as a parameter.

# Practice

Usually the official sites offer the best documentation and tutorials on how to use their tools, however google and youtube are always your best friends.

_Express official site:_

http://expressjs.com/

_Hapi official site:_

http://hapijs.com/

_This is a tutorial on using Express and MongoDB:_

http://cwbuecheler.com/web/tutorials/2013/node-express-mongo/

_This is a tutorial on Authentication using Passport:_

https://scotch.io/tutorials/easy-node-authentication-setup-and-local

# Credits

Written by [Andy Tung](https://github.com/andyytung).

Special thanks to [Mike Linde](https://www.npmjs.com/~jawjlindo) and [Ryan Wilson](https://www.npmjs.com/~icehunter) at Move Inc. for a presentation on NodeJS.

Also LearnCode.academy for great youtube videos. https://www.youtube.com/user/learncodeacademy/