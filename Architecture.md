# The Architecture of the Skills service

The Skills service will have a multilayer architecture.

## A Three-layer Architecture

![three-layer-architecture](https://user-images.githubusercontent.com/107263089/197194002-cd466244-7c87-4458-8e8e-7048c5d5d5c2.jpg)

### Presentation Layer

The presentation layer is the **user interface**. It displays information to the user and collects information from the user.

### Logic Layer

Also known as the application layer or the middle layer, the logic layer controls the service's functionalities. It deals with logical decisions, evaluations and calculations.
This is where **data is processed.**

### Data Layer

The data Layer is where **information is stored and retrieved**.

## A Single Page Application

The Skills service of matchmydev will be a SPA. 

It means it will have only one HTML file (which will hold the app skeleton), components, and a routing system.
We chose the SPA format for the Skills service because it corresponds better to the users' needs. Indeed, to create new categories or new skill categories, the users will want the page to load rapidly and to access easily to the different features. On the developers' end, the SPA format has the advantage of being simple to maintain.

MatchMyDev as a whole will be a MPA though, as each service will have a micro-frontend. This format has been chosen so that several teams of developers can work together on the same project, but on different services. This format for the whole project also corresponds better to the users' need. Indeed, to navigate between profiles, projects, skill creation and other features, having several pages will improve the users' experience. They will be able to navigate back and forth on the application.

## Front-end Structure

As the service is single page, it will have only one HTML file, named index.html.
The app will have several components written in JavaScript and CSS, as well as a routing system which will allow the rendering of the desired components.

Strings will be externalized, which means that they will not be hard coded in the HTML file, but will be rendered through JavaScript files and/or accessed from a JSON file. It will allow the app to be dynamic and it will improve the maintainability of the service. 

Indeed, we will have a specific JSON file in which we will find all our labels. This will help us because when one label needs to be changed, we'll be able to look for it in a single file instead of many.

This approach will also make i18n easier. For instance we will have one JSON file per supported language, which will help for the traduction of the app depending on the user's browser.

