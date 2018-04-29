## What is Angular?

Angular is one of the most popular open-source client-side JavaScript frameworks and it is super set of JavaScript that makes it easy to build applications with the web in HTML CSS and either JavaScript or a language like a Typescript to JavaScript and . It was specifically designed to build SPA (Single page application) in accordance with best practices for web development. It Developed and maintained by Google.

So, let us first understand JavaScript - It is a simple scripting language invented specifically for use in web browsers to make websites more. It is a client-side language, which means all the action occurs on the client's side of things.

The first version of Angular was created in 2009, and this was way ahead of its time. It solved lots of problems that have been fixed at the javascript language level.
With inadequacy, Angular team rewrote the framework from scratch. The improved version of angular knowns as Angular2 is very promising. Built right into the framework is a way to do application routing, communicating with web servers, and more. You won’t need any extra packages to get a basic but fully functioning web app up and running.

Angular also provides a whole ecosystem that called Angular CLI (stand for Command Line Interface) for building apps that includes a tool as well as solution for creating mobile web applications. It is a new tool that makes it easy to get projects started, generate components, routes or services, serve your projects and to run tests.

-![](https://qph.ec.quoracdn.net/main-qimg-f461e39bf3273763a1234972eb7d4fff)

*** 

## Features <br> 

### Bootstrapping a project<br>
It creates the initial project structure with a root `NgModule `and a root component and bootstraps it using the `platformBootstrapDynamic` method.

### Serving and live reloading<br>
The CLI starts a local web-server so we can view our application in the browser via `localhost:4200`.

### Code generation<br>
Using the CLI we can create components directives, services, pipes etc…​ all from the command line with all the necessary files, folders and boilerplate code included.

### Testing <br>
The generated code also comes with bootstrapped jasmine test spec files, we can use the CLI to compile and run all the tests with a single command.

Whenever the CLI detects changes to any file it re-runs all the tests automatically in the background.<br><br>


## Getting the tools - <br>

> Before work on Angular CLI, you must have Node.js and npm installed on your system. <br> <br>


## To install Angular CLI, run -<br>

The first step is to install it from npm: <br>

`$ npm install -g @angular/cli`<br>

Note: _The -g flag in the above command  being installed in a global scope._
<br><br>

`$ ng -v`<br>

It should output the version of the application that was installed, like so:

> ` Angular CLI: 1.7.0`<br>
>  `Node: 8.9.4`<br>
>  `OS: win32 x64`<br>
>  `Angular:`<br>
>  `...` <br> <br>

## Starting a new project -

First use your terminal to navigate to a directory that will be the parent directory of your project, then run this command:<br>

`$ ng new app-name`<br>

**Note : **_ng new allows you to generate a new angular project with all the boilerplate files._
<br>

This will create a folder called `app-name`.
<br>

Here is the structure of your new project and will look like :
> `├── README.md`<br>
> `├── angular-cli.json`<br>
> `├── e2e …`<br>
> `├── karma.conf.js`<br>
> `├── node_modules …`<br>
> `├── package.json`<br>
> `├── protractor.conf.js`<br>
> `├── src …`<br>
> `└── tslint.json`

<br>

## Serving your project- <br>

`$ ng serve` <br> 

This will run on local server at `http://localhost:4200`. It will also watch for changes in your project and refresh the page automatically. `cd` into it then run above command. <br> 

_This will be visible by default angular cli on screen_ -
![Angular cli by default](https://cdn-images-1.medium.com/max/1000/1*7w2GNnKMBhvfJpzmtg-w3w.png)

<br>

## Add Features to Your Angular project-
<br> 

You can use the `ng generate` command to add features to your existing project: <br>

**Add a class to your project:**<br> 
`ng generate class custom-class`

**Add a component to your project:** <br> 
`ng generate component custom-component`

**Add a directive to your project** <br> 
`ng generate directive custom-directive`: 

**Add an enum to your project:** <br> 
`ng generate enum custom-enum`

**Add a module to your project:** <br> 
`ng generate module custom-module`

**Add a pipe to your project** <br> 
`ng generate pipe custom-pipe`

**Add a service to your project** <br> 
`ng generate service custom-service` <br><br>


## Create a build - <br>

The `ng build` command is basically used for create a build file that generate a `dist` folder (bundles of all our javascript, css, html into a smaller set of files) which we can host on another site simply. <br> <br>

**This outputs these files  look like :** <Br> 
> `├── assets` <br>
> `├── index.html`<br>
> `├── inline.js`<br>
> `├── inline.map`<br>
> `├── main.bundle.js`<br>
> `├── main.map`<br>
> `├── styles.bundle.js`<br>
> `└── styles.map`<br>