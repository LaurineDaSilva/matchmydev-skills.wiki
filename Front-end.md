# Front-end Structure

As the Skills service is a [SPA](https://github.com/LaurineDaSilva/matchmydev-skills/wiki/Architecture#a-single-page-application), it will have only one HTML file, named index.html.
The app will have several components written in JavaScript and styled in CSS, as well as a routing system which will allow the rendering of the desired components.

Strings will be externalized, which means that they will not be hard coded in the HTML file, but will be rendered through JavaScript files and/or accessed from a JSON file. It will allow the app to be dynamic and it will improve the maintainability of the service. 

Indeed, we will have a specific JSON file in which we will find all our labels. This will help us because when one label needs to be changed, we'll be able to look for it in a single file instead of many.

This approach will also make i18n easier if needed. For instance we will have one JSON file per supported language, which would help for the traduction of the app depending on the user's browser if we publish the app in several languages.

# Error Handling

## Error 401 - Unauthorized

This error means the client's request cannot be completed because the client lacks valid authentication credentials for the requested resource.

In the Skills service, we'll handle this error with an error message and a link redirecting to the Authentication service and a link redirecting to the homepage.

## Error 403 - Forbidden

This error means that the server understands the request but refuses to authorize it. Re-authenticating doesn't solve the issue. 

We'll handle this error with an error message and a link redirecting to the homepage.

## Error 404 - Not Found

This error means the server cannot find the requested resource. 

We'll handle this error with an error message and a link redirecting to the homepage.

## Error 500 - Internal Server Error

This error means that the server encountered an unexpected issue and cannot fulfill the request.

We'll handle this error with an error message and a link redirecting to the homepage.