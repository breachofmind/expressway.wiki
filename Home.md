# Expressway for Node.js
__Expressway__ is an MVC microframework developed for [Node.js](https://nodejs.org) and [Express](https://expressjs.com/), heavily inspired by Taylor Otwell's [Laravel 5](https://github.com/laravel/laravel) for PHP. Though originally developed as a quick [MEAN stack](https://en.wikipedia.org/wiki/MEAN_(software_bundle)) for one-off short-deadline projects, it has since grown to be a modular and extensible framework.

Some key features:
- Express.js fantastic webserver
- MongoDB Database and `Mongoose` ORM
- MySQL Database and `Sequelize` ORM
- IoC (Inversion of Control) dependency injection
- Controllers and parameter binding
- Controller-wide and route Middleware
- Smart response rendering
- JSON REST-based API with basic CRUD (if you want it)
- Range-based pagination in JSON API
- Basic User authentication via `Passport`
- Session Storage with `mongo-connect` or `mysql-connect`
- Fully customizable provider modules, perfect for extensions
- CSV to JSON database seeding
- CLI utility for custom actions
- Locale support

## Getting started

### Install with Yeoman
The easiest way to get started is to ask the Yeoman for the generator. [Be sure to install Yeoman's CLI package first.](http://yeoman.io) Then, download the generator package:
```bash
npm install generator-expressway -g
```
Create a directory for your project to live, such as `/Sites/myApp`. Navigate to that directory and run the generator:
```bash
yo expressway myApp
```
Follow the prompts and __bam__, you automagically have everything you need to get started.

### Installing the package only
You can also install with `npm` into your project if you so choose.
```bash
npm install breachofmind/expressway --save
```

## Notes

### Why not use Laravel if you love it so much?
[Because it's PHP :(](https://eev.ee/blog/2012/04/09/php-a-fractal-of-bad-design/) Laravel is fantastic because Taylor Otwell is obsessed with clean, organized code and an open-source foundation which is something I admire. Also, you really can't beat NPM these days. Isn't it great that your entire stack is essentially one language - javascript?

### Contributing
Interested in helping make something great? Let me know.