#Technologies

To enrich our academic knowledge and to obtain a more robust solution, we will use a variety of top trending frameworks, third-party API’s, databases, and more. Below we will enumerate the technologies we intend to use.

##Node.js:

All our server-side components our implemented with node.js as the core server framework, but use different top layer web stacks, express.js and sails.js.

##Node.js - Express:

For our applications that use express.js web framework we will use the following architecture: 

![NodeJs Logical View.jpg](https://bitbucket.org/repo/Mr5kBzr/images/338487079-NodeJs%20Logical%20View.jpg)

##Node.js - Sails:

We decided to use sails.js as our web framework in some components, because of some useful features, like the waterline ORM, which provides a uniform API for accessing different database types, mysql, mongoDB, etc. as we can see in the next diagram.

![2.jpg](https://bitbucket.org/repo/Mr5kBzr/images/937305983-2.jpg)

##Databases:

In our system, we will have relational & document database models. The decision-making of the database for each application, was fundamentally based on the number of relations between models. E.g. the receipts management models have weak relations between each so we decided to use mongoDB, but on the other side, if we have a domain model with strong relations between models, we are better off with mysql, as it provides reliability & structure.

![3.png](https://bitbucket.org/repo/Mr5kBzr/images/496619212-3.png)

##WebSockets (socket.io):

WebSockets brings the ability to open a communication session between client & server, this is, enables real-time bidirectional event-based communication without having to poll the server for a reply. Socket.IO is a third-party transfer protocol that transports these abilities to a node.js app.

![4.png](https://bitbucket.org/repo/Mr5kBzr/images/2332733275-4.png)

## Auth0:

In our project, we will adopt the Single-Sign-ON (SSO) authentication protocol, centralizing our authentication in one server and redirecting all sub-systems authentication to this server. Nowadays, it is almost a necessity, due the rise of micro-services architectures, application-to-application exchange, and other reasons.
This approach advantages are: simplifies user experience, easier credentials administration, increases security (e.g. phishing attacks, unauthorized access policies), and more.
The biggest disadvantage is the risk of a Single Point of Failure (SPOF) for authentication, however that is why we will use an external and robust service like Auth0 which has a high availability rate, and brings us other features like two-factor authentication, anomaly pattern detection, etc., below we can see how our solution will look like with Auth0:

![5.png](https://bitbucket.org/repo/Mr5kBzr/images/830623149-5.png)

## WebGL.js - Three.js:

Three.js by Ricardo Cabello is a library built on top of WebGL, ensuring code is compatible across various browsers, in summary, Three.js is to WebGL what jQuery is to JavaScript.
We will use the framework to develop our static and/or real-time dashboards and, if possible, the optimized delivery plan route on a map.

## React.js:
React.js is a front-end framework developed by Facebook and internally uses Flux. Flux is not a framework or a library, it is simply a new kind of architecture that complements React and the concept of Unidirectional Data Flow, as shown below.

![6.png](https://bitbucket.org/repo/Mr5kBzr/images/2890476640-6.png)

Flux is probably better explained by explaining its individual components: 
 
1. Actions - Helper methods that facilitate passing data to the Dispatcher.
2. Dispatcher - Receives actions and broadcasts payloads to registered callbacks.
3. Stores - Containers for application state & logic that have callbacks registered to the dispatcher.
4. Controller Views - React Components that grab the state from Stores and passes it down via props to child components.

A typical Flux architecture will leverage this Dispatcher library, built on top of Node.js' EventEmitter module in order to set up an event system that helps manage an applications state. It is basically the manager of this entire process, the central hub for your application. As for the controller view, they are really just React components that listen to change events and retrieve Application state from Stores. They then pass that data down to their child components via props.

![7.jpg](https://bitbucket.org/repo/Mr5kBzr/images/69129362-7.jpg)

##Angular 2:

Angular 2 is also a front-end framework, similar to react.js, for building client applications in HTML and either JavaScript or a language like TypeScript that compiles to JavaScript.
We already developed, during the ARQSI classes, the Medical Receipts SPA component using this framework. 
The main architecture is shown below.

![8.png](https://bitbucket.org/repo/Mr5kBzr/images/250487265-8.png)

---

[Back to Overview](Overview.md)