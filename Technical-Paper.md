library and architectural choices, use of data formats, used algorithms, etc..

## Technologies used - the MERN stack
This web application is created using the following technologies:
* React
* NodeJS 
* Express
* MongoDB

## Architecture - Separation of Concerns and Component-Centred Design
In terms of software design, this application follows an MVC (**M**odel **V**iew **C**ontroller) pattern.

<img src="https://upload.wikimedia.org/wikipedia/commons/a/a0/MVC-Process.svg" alt="MVC pattern - RegisFrey [Public domain], from Wikimedia Commons" width="300">

This classical design pattern's benefit is its modular structure that enables the **Separation of Concerns**. 
Properly separated concerns facilitate development because individual sections can be reused and also modified without changing other sections that are not involved in the specific concern.

Nevertheless, this pattern is not followed strictly, as the Views are not realized by a templating system, which strictly divides logic and and markup, but by usage of the frontend framework **React** - that follows a **component-centered** design pattern.

This allows Javascript logic, HTML and CSS to be encapsulated in a React component and used modularly in web applications.

Mit Hilfe der eingebauten, an XML angelehnten Template-Sprache JSX (Javascript XML) steht optional eine Syntax für die Deklaration von React-Komponenten zur Verfügung, welche es erlaubt, Javascript-Logik, HTML und CSS in eine React-Komponente einzukapseln und modular in Web-Applikationen einzusetzen.

Anders als bei strikten MVC-Modellen wird in React ein komponentenzentriertes Modell vorgeschlagen, welches Logik für Interaktion und Darstellung innerhalb eines Objekts bündelt. Dies wird insbesondere aufgrund der weitverbreiteten strikten Trennung zwischen Markup und Logik in Form von Templating-Systemen oft kritisch gesehen.

