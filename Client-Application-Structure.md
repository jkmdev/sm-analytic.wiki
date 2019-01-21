# ClientApp

Files in 'ClientApp' configure various app-wide series will do/how, and what dependencies the application is using. They are not angular-specific and will:
- keep track of front end dependencies (package.json, package-lock.json)
- configure the test runner called karma (karma.conf.js)
- configure the angular command line environment (angular-cli.json)

# ClientApp/src

Files in 'src' are more config/global files, but ones specific to Angular.

# ClientApp/src/app

Files in 'app' contain the actual code for the application. The top level contains the source code, styling, tests for the application level container. This container holds all the pages, components and routing for the app. Read the sections below for more info on this application structure.

## Component Architecture

Individual components follow the MVC pattern and dictate the UI for our application. Each component has a template/view, a controller/class, and state (shared between the controller and view through event and property binding).

![](https://angular.io/generated/images/guide/architecture/component-databinding.png)

Components are almost always nested in other components. One component's template will contain html for another component, which in turn might have another component in its html, etc.

![](https://angular.io/generated/images/guide/architecture/component-tree.png)

Our application makes heavy use of nested components according to a specific application structure, which the following diagram shows. The top image is what the view will look like considering this structure. Below it are a legend showing what type of thing each sub component is, and where you can find it in the folder structure.

![](https://i.imgur.com/QVOb0AY.png)

### To Note

- The application has multiple features.
- Each feature has multiple pages.
- Each feature will make use of feature-specific components (e.g. only the dashboards will use graphs).
- Feature-specific components can be nested inside a specific feature page, or in the page for the feature itself. 
- Some components are so commonly used that they will be used across the entire application. Examples include buttons, text inputs, alerts, etc. These are stored in the shared folder for this reason.

## State

Each component has it's own state, but how do we manage state shared by multiple components? There are many different ways of approaching this, some better than others. The hardest thing about our frontend will likely be keeping track of its shared state cleanly and properly.

Thankfully we can make use of ngrx to do this. It is originally a React concept, however this implementation re-purposes it for angular. Read [this](https://gist.github.com/btroncone/a6e4347326749f938510) for an in-depth guide.

### Rules

1. Don't write all state in the store. If a component has state specific to it and only it, write it in the component's class/controller. Only put things in the store if they're shared across multiple components.

Why? Storing everything in the store will make it difficult to keep track of everything later on.

TBD

## Interacting with the backend

TBD

## Styling

This project uses SASS for styling, however if you want to avoid using it you can write regular CSS in .scss (SASS) files as well.  

Up for discussion: 

- being strict with SCSS or more casual
- using [BEM](http://getbem.com/introduction/).
- using Bootstrap 4 instead of 3
- Angular Material instead of Bootstrap?
- using eslint/prettier
