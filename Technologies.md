This page contains information about the technologies chosen for this project. The project is broken down into a front end and a back end.

#### Front End
The front end of this application was developed using the [Angular 2](http://www.angular2.com/) framework. This allowed me to take advantage of TypeScript, which is a superset of Javascript, that offers more structure. Angular 2 has many other advantages over its predecessor such as it's component orientated design and it's much improved routing and dependency injection. However, one of the major problems with the first version of Angular was it's digest cycles and the use of `$scope` which have been completely replaced with zones in Angular2.

For designing the application I chose to use the [Bootstrap 4](https://v4-alpha.getbootstrap.com/) library and [Sass](http://sass-lang.com/). Bootstrap allows for a more responsive design and cross browser compatibility. Sass, which is an extension of CSS3, was used mostly for its use of variables which reduced duplication and improved consistency throughout the applications design. Bootstrap [dropped support](http://v4-alpha.getbootstrap.com/migration/#components) for the Glyphicons icon font in version 4. I used this opportunity to experiment with another icon font called Font Awesome, rather than using the upstreamed version of Glyphicons.

A module bundler tool was also required as TypeScript and Sass cannot be rendered in a browser. Webpack was the module bundler of choice as it is considered the de facto standard. According to the [Angular docs](https://angular.io/docs/ts/latest/guide/webpack.html):

> Webpack is a popular module bundler, a tool for bundling application source code in convenient chunks and for loading that code from a server into a browser.

#### Back End
This project also includes an API, written in Python using the [Flask](http://flask.pocoo.org/) micro framework. The API is primarily used to interact with the databases and manage user authentication. More information on the API is available on the [Features](https://github.com/KeithWilliamsGMIT/3rd-Year-Project/wiki/Features) page of this Wiki.

Two databases are used in this project. The first is [Redis](https://redis.io/), which is an in-memory key-value store. Redis is used for sending messages. The second database that is used is [MongoDB](https://www.mongodb.com/), which is a document store. Since Redis is an in-memory database it was necessary to use another database for persistence.

Python interacts with these databases though the two drivers listed below.
+ [Redis driver](https://pypi.python.org/pypi/redis)
+ [Python driver](https://pypi.python.org/pypi/pymongo)