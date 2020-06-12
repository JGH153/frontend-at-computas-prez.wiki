## Prerequisites
* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
* [node (LTS)](https://nodejs.org/en/download/)
* Angular CLI - run 'npm install -g @angular/cli' in command line
* A good front-end editor (we suggest [VSCode](https://code.visualstudio.com/))

## Creating an angular project
* (optionally) Create a new github repo, and clone it locally
* Navigate to folder in a terminal 
* Generate new project with (replace YourProjectName ): `ng new YourProjectName --directory ./` and select routing(yes), and SCSS.
* Serve project with `ng serve`
* Open [localhost:4200](http://localhost:4200/) in the browser of your choice 

## Adding material design 
* Stop the ng serve command
* Run `ng add @angular/material`
* Select a theme
* "Set up global Angular Material typography styles?" **Yes**
* "Set up browser animations for Angular Material?" **Yes**
* Serve project with `ng serve`
* Open [localhost:4200](http://localhost:4200/) in the browser of your choice 

## Add normalizer
* https://necolas.github.io/normalize.css/
* Install with npm `npm install normalize.css --save`
* add to styles.scss: `@import "~normalize.css/normalize.css";`
* Restart ng serve

## Creating first component
* Run `ng generate component Home` (or just `ng g c Home`) in project root folder
* Open angular project in VSCode and navigate to src/app/
* Add Home component to `app-routing.module.ts` by adding it to `const routes` like so:

`
const routes: Routes = [
  {
    path: '',
    component: HomeComponent
  }
];
`

* View in browser at [localhost:4200](http://localhost:4200/)

## Continue learning Angular
* https://angular.io/docs
* https://www.udemy.com/course/the-complete-guide-to-angular-2/

## Hosting with Firebase
* Will show
* https://github.com/firestoreworkshop/frontend/wiki/Publish-webpage-to-firebase
