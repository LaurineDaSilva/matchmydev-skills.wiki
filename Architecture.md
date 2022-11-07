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

The data layer is where **information is stored and retrieved**.

## A Single Page Application

The Skills service of matchmydev is a SPA. 

It means it has only one HTML file (which will hold the app skeleton), components, and a routing system. It allows the separation of concerns, the externalization of static messages, and string interpolation.
We chose the SPA format for the Skills service because it corresponds better to the users' needs. Indeed, to create new categories or new skill categories, the users will want the page to load rapidly and to access easily to the different features. On the developers' end, the SPA format has the advantage of being simple to maintain.

MatchMyDev as a whole is a MPA though, as each service has a micro-frontend. This format has been chosen so that several teams of developers can work together on the same project, but on different services. This format for the whole project also corresponds better to the users' need. Indeed, to navigate between profiles, projects, skill creation and other features, having several pages will improve the users' experience. They will be able to navigate back and forth on the application.

