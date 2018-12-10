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

React allows the encapsulation of Javascript logic, HTML and CSS within a component which can be used modularly.
By making use of the concept of a "Virtual Dom", the framework is able to only update changing parts of the DOM which enhances performance.

Communication between the client- and the server-side of this application is realized via an **API** that was provided by the boilerplate code that was used.

Persistency is provided by a non relational database (**MongoDB**).