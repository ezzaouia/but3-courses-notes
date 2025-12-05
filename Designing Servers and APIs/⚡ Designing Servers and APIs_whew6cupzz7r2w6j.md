---
{}
---

# ⚡ Designing Servers and APIs

---

# Introduction - Server-side Programming

In this course we will learn about server-side programming. We will practice using NodeJS. NodeJS uses JavaScript on the server. It has a number of built-in APIs to build different types of apps, such as web apps, realtime apps, command line apps, and many more.

## Prerequisites

- Basic understanding of JavaScript

## Learning Objectives

- Explain what server-side programming is
- Describe how NodeJS and its event-driven architecture work
- Identify when to use NodeJS
- Master asynchronous techniques: callbacks, promises, and async/await for server-side programming
- Describe how http request/response workds
- Explain http URLs, routes, and middlewares
- Design and build APIs using NodeJS, including http and middlewares
- Apply learned concepts in a capston project

# Server-side Programming

Content-rich and dynamic websites rely on server-side programming. This is a technology to deliver customized information in response to HTTP requests. Major websites use server-side programming.

For example, Google, Twitter, Facebook, and Amazon websites rely on millions of items stored on servers. As a user navigates these websites, the client communicates with servers to dynamically search, find, and render customized pages to the user.

Two argument to keep in mind:

1.  Content-rich websites can not run fully on the client-side, simply because the browser can not handle all the data needed by such web sites.
2.  In the same way, such websites can not be rendered fully as static web pages, simply because it is extremely difficult to render and store all the possible pages upfront on the server.

Other reasons for using server-side programming include security (e.g., storing sensitive data, passwords, and keys), performance (e.g., larger CPU and GPU processing units), interaction with other services (e.g., authenticating users, sending emails to users, etc.), and access to OS level functionalities (e.g., file system, etc.).

Thus, modern web apps use a combination of both: client and server-side programming.

## Static Versus Dynamic Content

A server can serve static and dynamic content.

- Static content (e.g., a web page) is served as-is.
- Dynamic content is processed (e.g., queried from a database), perhaps formated, personalized, and then served to the client.

## Server-side Frameworks

Like web frameworks React, Vue, Svelte, and others, there are server-side frameworks. They provide collections of functions and building blocks to solve common problems, speed up development, and simplify programming tasks for the server. For JS developer, NodeJS is one of the widely adopted framework for the server. Other more specialized frameworks on the top of Nodejs exist. Among these frameworks are ExpressionJS and SocketIO. Latter on, we will learn more about NodeJS, ExpressionJS, and SocketIO.

Keep in mind that a current trend is what is called meta-frameworks. In the JS jargon, meta-frameworks are frameworks that aim to provide one toolchain to build an app that has client-side and a server-side. Here parts of the code of the app that do not need web APIs will run on the server. The parts that need web APIs will run on the client. Among the meta-frameworks we have NextJS, NuxJS, and Astro. We will use Astro in one of our project.

Servers allow us to program many things, including access to IO (input-output), such as databases and file systems, HTTP request/response, socket communication, user authentication and authorization, session management, and templating.

## IO (Input-Output)

In computer-science, IO often refers to communicating with databases or file systems of the machine. In fact, a database is simply files that are stored on a machine, the files contains all the data that is started in a database. Server-side programming allow us to communicate with the IOs to store, modify, and retrieve information.

## HTTP Request/Response

HTTP stands for Hypertext Transfer Protocol. It is the computing protocol used to transfer data between a web server and a web browser. When you type a URL into your web browser and press enter, the browser sends an **HTTP request** to the server. Then, the server handles the request and responds with the requested resources. The response can be a web page, a JSON object, a string, etc.

Simply put, HTTP is a transportation system for data over the internet. By analogy, this is similar to a physical transportation system, such as railways and highways.

## Socket Communication

Socket communication is a way for two computers to establish a connection and communicate with each other over a network. It allows data to be sent and received between the two devices, enabling them to exchange information in real time.

In simpler terms, socket is like a phone call between two people. One person sends a message (data) to the other person, who then receives and responds to it. Similarly, in socket communication, one computer (socket) sends data to another computer's socket over a network connection. Socket works using events. A a socket can **_listen_** to receive events (messages) and can **_emit_** (sends) messages to others. Socket technology are mainly adequat for realtime communication and notification, such as chat messaging and video-conferencing.

## User Authentication and Authorization

User authentication and authorization help ensure control access to resources on a website or web application. User **_authentication_** is the process of verifying the identity a user. When a user wants to access a website or web application, they need to prove who they are. This is usually done by providing a username and password, but can also involve other methods like biometrics or two-factor authentication.

User **_authorization_**, on the other hand, determines what actions a user can perform within the application once they have been authenticated. It involves setting permissions and access levels for different parts of the application based on the user's role or privileges. For example, an administrator might have full access to all features, while a regular user might only have permission to view certain pages or perform specific actions.

I summary, user authentication ensures that users are who they claim to be, while user authorization controls what actions they can perform within the application. By implementing these security measures, developers can safeguard their applications from unauthorized access and potential security breaches.

Information about the authentication and authorization of users are done in the server not in the browser. Imagine that all the passwords of the users are stored in a JavaScript variable of a web page, anyone can inpect the web page with a browser and see the passwords. Remember, the browser is not safeguarded and all sensitive operations should be performed in the server.

## Templating

Templating in server-side programming is a technique used to separate the structure of a web page from its content. It allows developers to create reusable templates that can be populated with dynamic data before being sent to the client's browser. For example, Twitter website has a top-bar, left-side bar, right-side bar, and feed view in the middle. The feed is more dynamic than the rest. Using templating, different parts of Twitter can be populated with their data and updated. Templating helps to maintain consistency in the design of a website and makes it easier to manage and update.

## Session Management

Session management in web development refers to the process of maintaining user sessions on a website or web application. A session is created when a user visits a website and ends when the user closes the browser, logs out, or the session expires. Using session management, a website can know which user is accessing what while the user navigates the website.

Session management can be implemented using various techniques. One common approach is using browser cookies to store session information. Cookies can be set, retrieved, and deleted using JavaScript.

For more secure session management, you may want to consider using server-side techniques, such as JSON Web Tokens (JWT) or sessions stored in a server.

## Benefits of Server-side Rendering

- Efficient storage and processing of information
- Personalized delivery of user experience
- Control access and security
- Session and state information
- Notification and communication

# Server-side Rendering

Most major websites use server side rendering to dynamically serve different information to the browsers when needed. The rendering, what information we serve (render) to the client depend on a number of factors.

For example, Google renders a list of web pages links depending on the user profile, search query, and other information. Twitter renders information depending on the user profile, whether the user is logged in or not, etc. The information that Google or Twitter have is typically stored on their servers. We, the users, use web clients to communicate with the servers. And, there are different types of servers and clients. For example, we have web servers, email servers, files servers, database servers, print servers, etc. Similarly, for the client side, we have web client (e.g., chrome, edge, firefox, brave, etc), email client, FTP client, db client (e.g., pg admin), etc. Here we will focus on **_web_** servers and clients. The web servers and clients can communicate (exchange) data. The protocol that enables web clients and servers to communicate is called **HTTP**.

## HTTP

Browsers communicate with **_servers_** using HTTP protocol (**H**yper**T**ext **T**ransfer **P**rotocol). Opening a web page, clicking on a web page link or sending a form, will send an HTTP request to the server. The server will then process the request and returns a response to the browser. This pattern is known as request/response communication. In this pattern the client initiates the communication.

### **HTTP Request**

Sent by a client to a server. It includes:

- URL: the url (Uniform Resource Locator) is an identifier of a specific resource located on the server
- HTTP method: GET, POST, PUT, PATCH, DELETE, etc
- Additional information: url parameters, cookies parameters, or a request body parameters

### HTTP Response

Sent by a server in response to an HTTP request. It includes:

- HTTP Status Code: a code indicating the success or failure of the request
- Reponse headers: providing additional information about the response)
- Response Body: containing the requested content or error message

## Static Rendering

Static rendering might, for example, concerns static sites. In this type of rendering the web pages are already created and served to the browsers as-is. We say that all the web pages of the site are static and their content is pre-generated.

![{width=auto,height=auto}](attachments/static-rendering.png)

## Dynamic Rendering

Dynamic rendering concerns dynamic website and apps. Instead of serving the same static content, they render differnent contents based on personalized templetes, information, and data. For example, Twitter will render different feed depending on the user.

![{width=auto,height=auto}](attachments/dynamic-rendering.png)

# Introduction to NodeJS

Nodejs (or node for short) is an open-source JavaScript runtime environnment. It is based on Google chrome V8 runtime. Node enables developers to create all kind of JS project and tools, in particular, server-side ones. Node runs chrome V8 outside the browser context. Therefore, node does not have access to the browser Web APIs (<https://developer.mozilla.org/en-US/docs/Web/API>). Removing Web APIs makes Node very performant. For example, when we are on the server, we can not use `window` and `document` objects (e.g., `document.getElementById`, etc.). Just remember, Web APIs don’t exist on the server.

![{width=auto,height=auto}](attachments/nodejs-event-loop.png)

## Single Process

Using the V8 single thread event loop, Nodejs runs in a single process as well. It provides asynchronous I/O (input/output) APIs so that JS code runs without blocking the main thread. For example, when reading from a file system, database, or a network (which are blocking), Node, will continue performing non-blocking operations and resume blocking operations when their responses come back. This is a powerful model that makes a single thread system very efficient.

## Access To OS Level APIs

NodeJS allows us to program many things using JavaScript, including access to IO (input-output), such as databases and file systems, communicating using HTTP request/response, socket, managing user authentication and authorization, managing user sessions, templating, and many more. In other terms, servers allow us to access OS level APIs, the functionalities that are of a machine.

You can explore NodeJS documentation in this website: <https://nodejs.org/docs/latest/api/>

## Advantages of NodeJS

- Using JavaScript, a flexible programming language (compared to Java, PHP, or Python)
- Single language for front and back. No need to learn a new language for the backend
- Optimized performance, e.g., real-time, non-blocking events
- Access to JS toolchain and NPM, with millions of libraries and packages ready to be used in the backend and frontend
- Portability, nodejs runs on MS OS, MacOS, Linux, and many more
- Share code and logic between the server and client

## Types of Applications

You can build many types of applications using NodeJs, including

- HTTP web servers
- Microservices or API backends
- Realtime backends
- Internet Of Things (IoT) , e.g., microcontrollers
- Interactive command-line interfaces (CLI)
- Code libraries and utilities
- Code packages for NPM
- Automation scripts, e.g., to processs files, etc.

# Lab - Getting Started With NodeJS

One of the advantages of using NodeJS is working with NPM (Node Package Manager).

## Installing NodeJS

Here are the steps to set up a dev environment for NodeJS and VS Code.

- Install Node.js: Go to the Node.js website ([https://nodejs.org/](https://nodejs.org/fr/)) and download your operating system's latest version of Node.js. Follow the installation instructions.
- Install VS Code: Go to the VS Code website (<https://code.visualstudio.com/>) and download your operating system's latest version of VS Code. Follow the installation instructions.

## Node REPL

NodeJS has a REPL mode (read-eval-print loop). It is useful for quick testing of code. REPL is an interactive application that runs in the terminal.

REPL will:

- **Read**: Reads and parses the user's JavaScript code input (or shows an error if the code is invalid).
- **Eval**: Evaluates the entered JavaScript code.
- **Print**: Prints the computed results.
- **Loop**: Loops and waits for the user to enter a new command (or exits if the user enters **ctrl-c** twice).

To enter the REPL mode, type the following in a terminal:

```js
node

// output
Welcome to Node.js v21.0.0.
Type ".help" for more information
```

Once inside REPL mode you can write JS code and see the results. For example:

```js
console.log("Hello World, from the REPL.");
```

```js
3 + 4;
```

```js
i = 0;
while (i < 5) {
  console.log("Loop ", i);
  i++;
}
```

To exit the REPL mode press `Ctrl+C`

```js
// output
To exit, press Ctrl+C again or Ctrl+D or type .exit
```

## Creating an NPM Project

It is very easy to create a NodeJS project using NPM. Here are the steps:

- Create a folder, for example, `node-lab1`
- Open a terminal inside the folder `node-lab1`
- Type the command `npm init` and follow the steps

The npm init command inilialize a nodejs project. When runing it you will be asked to complete a few steps about the project. The command creates an important file called `package.json` inside the project folder.

## Package.json

Here is an example of package.json, it is a JSON file.

```json
{
  "name": "node-lab1",
  "version": "1.0.0",
  "description": "",
  "main": "script.js",
  "dependencies": {},
  "devDependencies": {},
  "scripts": {
    "test": "echo "Error: no test specified" && exit 1"
  },
  "keywords": [],
  "author": "",
  "license": "ISC"
}
```

Three important parts in the package.json: **_dependencies, devDependencies, and scripts._**

Package.json stores other meta-data for a project, such as project name, version, etc.

## Dependencies and **_DevDependencies_**

Dependencies are the libraries that the nodejs project uses at runtime. Dependencies will be bundled and packaged with the project in production mode.

DevDependencies are libraries used only for development. They are not added to the bundle in production mode. For example, librairies that we use to build or safe check a project (safety-net) are installed as devDependencies.

All the dependencies are installed inside a the folder **node_moduels**. The folder node_module is created automatically when we install the first dependency and it is located inside the project folder.

## Scripts

Scripts are the terminal commands that execute JS tasks in the project. We often have tasks like `start`, `build`, `test`, and `lint` in a project.

Here is the format of the NPM scripts:

```json
"scripts" : {
  "<action-name>" : "<script-command>"
}
```

```json
scripts" : {
  "start" : "node ./src/index.js",
  "test": "jest",
  "build": "tsc",
  "lint": "eslint"
}
```

To run a script we the following format:

```json
npm run <action-name>
```

For example:

```js
npm run start
```

## Lock.file

Package managers have a file called **_lock_** file. For npm is called `package.lock`**_,_** for yarn is called `yarn.lock`. The lock file is always generated by the manager and should never be changed manually. It contains the fixed versions of the dependencies that the project depends on.

A project may depend on different dependencies with different versions. Dependencies of a project also have their own dependencies. In addition, dependencies depend on each other. Package managers will parse all the dependencies in a project including their sub-dependencies and resolve the dependency tree for a project. The resolved dependency tree is written in the lock file.

# NodeJS Working With Packages

NodeJS packages are librairies that other developers created and made available for the community.

We can find and download packages from different sources. Some of them are:

- **Registries**: are collections of packages, like the npm registry (<https://www.npmjs.com/>). You can also host your own registry.
- **Repositories**: like GitHub, we can install packages directly using the URL of a repository on GitHub.
- **Files**: We can install packages from local folders or zipped files, useful for testing our own packages.
- **Directories**: we can also install a package directly from a directory.

## Choosing a Dependency

Always look for dependencies that are open source and actively maintained. Github is a good place to find good dependencies. Also, it is good practice to look for dependencies with less to zero dependencies. By doing so you:

- Minimize the bundle size
- Lower the risque of conflict between dependencies
- Lower the risque of dependencies becoming obsolete

Other considerations include:

- **Popularity**: A package's popularity can indicate its quality
- **Licensing**: If you plan to sell your software, ensure all dependency package licenses allow for reuse and resell

## Installing a Package

To install a package use the command `install`

```js
npm install <package-name>

// or

npm i <package-name>
```

When you run the npm  `install` command, the npm connects to a global registry (npmjs.com), fetches the package, and places it inside the `node_modules` folder at the root of your project. This command will the package as a dependency. The dependency will be added to the file package.json.

To install a package as a dev dependency, add the arugment `—save-dev`

```js
npm i <package-name> --save-dev

// or

npm i <package-name> -D
```

## NPM Help

NPM has a hepler utility using the command `—help`:

```js
npm --help
```

# Lab - Working With Packages

In this unit we will practice working with packages in NodeJS.

## Prerequisites

- [ ] Basic knowledge of NodeJS and npm
- [ ] NodeJS installed on your machine
- [ ] A code editor (e.g. Visual Studio Code)

## Exercise 1: Project Setup

- [ ] Create an NPM project called `lab-nodejs-packages`
- [ ] The project sould have a main file: `src/index.js`
- [ ] A script `start` to run `src/index.js` usin node

## Exercise 2: Colorful Console.log

The goal of this exercise it to install and use a package to add colors to console.log. To do so we will use \`chalk\`.

- [ ] Explore the documentation of [chalk](https://github.com/chalk/chalk).
- [ ] Install chalk
- [ ] Import chalk
- [ ] Create a function `colorfulLogger` that takes two arguments: message (string to log in the console) and color (the color for the log)
- [ ] Test your code

## Exercise 3: Logger With Timestamp

The goal of this exercise it to install and use a package to add a timetamp to `colorfulLogger`. To do so we will use` date-fns`.

- [ ] Explore the documentation of [date-fns](https://github.com/date-fns/date-fns).
- [ ] Install date-fns
- [ ] Import date-fns
- [ ] Add a timestamp to your logger function using `date-fns` using this pattern 'yyyy-MM-dd HH'.
- [ ] Test your code

## Exercise 4: ASCII Art With Console.log

The goal of this exercise it to install and use a package to add ASCII art to `colorfulLogger`. To do so we will use figlet.

- [ ] Explore the documentation of [figlet](https://github.com/patorjk/figlet.js).
- [ ] Install figlet
- [ ] Import figlet
- [ ] Add a third argument to your logger function, `isAscii` if `isAscii` is `true` log using ascii art otherwise log using text.
- [ ] Test your code

# How NodeJS Works

NodeJS use JavaScript Runtime. In computer science, a runtime means a sytem that executes (runs) some tasks or code. Here, runtime is the system that executes JavaScript code, which is V8 (see [[/notes/Introduction to NodeJS]]). This unit explains how NodeJS manages tasks using JS runtime.

## Two Types of Code in JS

In JS there are two types of code: (1) synchronous and (2) asychronous. Let us cover each.

### Sychronous Code

Sychronous code happen in order —instruction by instruction. Like in “realtime” for the sake of simplicity. Each synchronous instruction does not depend on any other OS or Network (e.g., HTTP) resources to complete. For example, the below `code` is synchronous:

```js
function add(a, b) {
  return a + b;
}

// add, when called, it happens in 'realtime' and the variable sum get the return which is 8.
// Then the runtime moves to the next instruction, etc.
const sum = add(3, 5);

const n1 = 2;
const n3 = 4;

// same happens in 'realtime'
console.log("n1, n3 ", n1, n3);
```

The above code does not need any OS or Network resources to complete. It is synchronous. When synchronous code is run is runs in realtime.

### Asynchronous Code

Asynchronous code does not happen in realtime. By way of analogy, asynchronous code is similar to McDonald's. When we go to McDonald's to place an order, we don’t receive our order in realtime. We place the order and then wait for it to be completed (ready). Similarly, asynchronous code takes time to complete. For example, running a query to retrieve data from a database does not happen in realtime. It takes time to complete. So, we execute asynchronous code, but the operation will happen at a later time (asynchronously). This means, we execute the code and at a later time we get the results.

Therefore, an asynchronous operation requires us to write our code in a way to handle the results _when_ the operation will be completed in the future (with success or failure).

Simply put, asynchronous code is a way to write code that does not wait for the results to complete _synchronousely_ and resumes back when the results is completed. We will explore _how_ to to so in JS code latter on.

### Non-blocking Event Loop

JS runs in one single thread, called event loop, as seen in [[/notes/Introduction to NodeJS]]. All the JS operations (code) needs to run in sequence in this event loop. The event loop is **non-blocking for asynchronous code**. This means that when a code is asynchronous, the event loop, will not stop and wait for the asynchronous operation to complete. Instead, the event loop will continue performing other operations and resumes asynchronous operations when completed. This is what makes the event loop of JS very efficient.

Keep in mind that event loop is **blocking** for synchronous code. Because synchronous code does not depend on blocking resources (OS, Network, etc.) it is generally very fast to execute. However, if we have, for example, a loop on handred of thousends of items, it will block the event loop. There are optimization techniques to avoid blocking the event loop with synchronous code, such as batch processing, but this is beyond the scope of this module.

Now, imagine if we have a **blocking** event loop for asynchronous code, each time we run an asynchronous operation, we stop until it complete. This will make JS useless. For example, all the web operations, such as buttons clicks, will freeze the page until they are completed.

Non-blocking event loop is a way to work with asynchronous code efficiently. When JS has an asynchronous operation it adds it to a queue of events and continues working on the next task. When the asynchronous operation is completed it resumes it using a callback.

## Asyhchnrous Techniques

There three asynchrous techniques in JS.

- Callbacks
- Promises
- Async/await

### Callbacks

Functions in JS (and any other programming language) are meant to be called. A function is useless if it is _declared_ and never _called_. There two ways to call a function. We can call a function explicitlly using `()`. Also, we can have another function call a function. A **_callback_** is a function that is passed as an argument to another function. This other function that takes a callback as an argument will then call the callback 👻. Here is an example:

```js
// cb is for saying callback
function callTheCallback(cb) {
  if (typeof cb === "function") {
    // calling the callback
    cb("success", null); // notice: callTheCallback passes arguments into cb
  }
}

function myCB(status, error) {
  console.log("Do some work");
  console.log("Work status: ", status);
}

// calling callTheCallback which will then call myCB
callTheCallback(myCB); // output:
// Do some work
// Work status: success
```

This pattern of callbacks is the corner stone of asynchrouns code in JS. Basically, asynchrouns operations are registered with the work to be done (code) and a callback function to receive the results. When the asynchrouns operation is completed the callback is triggred (called) with the results as arguments.

Before async/await and promises (see below), callbacks were the main way to handle asynchronous code in NodeJS.

The order of arguments in a function is important. The callback function is the last parameter of the function.

```js
// Callback function is the last parameter
function(arg1, arg2, argN, callback) {
  // ...
}
```

Keep in mind that the the name of the function in your code or other APIs might not be called `callback`. It could be called `cb` or `done` or `next or resolve or reject`. The name of the function isn't important, but the order of the arguments is important.

Another challenge or the callbacks patterns is that there is no indication using some JS syntax that the function is asynchronous. A developer needs to know that the function is asynchronous by reading the documentation or reading the code.

#### Example of Callback

In the below example we read a file using NodeJS `fs` module.

```js
// Asynchronous example using a callback

// fs: file system module from NodeJS
import fs from "fs";

// relative path to file
// the txt file contains: Content of the file.txt
const filePath = "./notes/file.txt";

// callback
const callback = (error, data) => {
  if (error) {
    console.log("An error occurred...: ", error);
  } else {
    console.log(data); // Content of the file.txt
    console.log("Done!");
  }
};

// async request to read a file
//
// parameter 1: filePath
// parameter 2: encoding of utf-8
// parmeter 3: callback function
fs.readFile(filePath, "utf-8", callback);

console.log("Last LINE of this js file...");
```

The results of the code

```bash
Last LINE of this js file...
Content of the file.txt
Done!
```

Notice “Last LINE of this js file...” is executed first because it synchronous.

We can also write the code without a named function:

```js
// async request to read a file
//
// parameter 1: filePath
// parameter 2: encoding of utf-8
// parmeter 3: callback function
fs.readFile(filePath, "utf-8", (error, data) => {
  if (error) {
    console.log("An error occurred...: ", error);
  } else {
    console.log(data); // Content of the file.txt
    console.log("Done!");
  }
});
```

NodeJS has a set of APIs using asynchronous

```js
// Synchronous example without callback

import fs from "fs";

const filePath = "./note/file.txt";

try {
  // request to read a file, here we will wait until the read file is completed
  const data = fs.readFileSync(filePath, "utf-8");
  console.log(data);
  console.log("Done!");
} catch (error) {
  console.log("An error occurred...: ", error);
}
```

## Asynchronous and Synchronous APIs in NodeJS

NodeJS provides both synchronous and asynchronous for some APIs. This is the case for File System module of NodeJS. Depending on the use cases, sometimes we don’t need asynchronous code. Meaning, the code will wait for the operation to complete. For example, if we are writing a JS script to read and write files (and there is no users waiting), we don’t need asynchronous code here. However, for server-side programming in the context of web or backend APIs use asynchronous code to avoid blocking the event loop.

# Lab - Callbacks

In this unit we will learn about callbacks. Callbacks are an essential concept in JavaScript and NodeJS, particularly when dealing with asynchronous operations. In NodeJS, many operations, such as file reading, network requests, and database queries, are **non-blocking** and **asynchronous** by default. Callbacks provide a way to handle these asynchronous operations and execute code after the operation completes.

## What is a Callback?

A callback is function that is passed as an argument to another function.

## Example: A Basic Callback

One way to simulate asynchronous operations is using the function setTimeout. SetTimeout will delay the execution of the code until a a time-delay (in milisiconds) is . This is like setting a timer on a smartphone, when the timer is done we get notified. Here the notification will be running the code.

```js
function greet(name, callback) {
  setTimeout(() => {
    callback(`Hello, ${name}!`);
  }, 1000); // Simulating asynchronous operation
}

// Calling the greet function with a callback
greet("Alex", (message) => {
  console.log(message);
});

// Similary to
const cb = (message) => {
  console.log("Another way ", message);
};

const name = "Sara";

// cb is just an argument
greet(name, cb);
```

## Exercise: Callback Hell

Callback hell refers the nesting of callbacks. This can be harder to follow and there are new ways to avoid nesting using async/await or promises.

Write three functions each takes a callback. The functions can be nested and run in sequence to show the following:

```js
Step 1 completed.
Step 2 completed.
Step 3 completed.
All steps completed.
```

Here is a starter:

```js
step1(() => {
  step2(() => {
    step3(() => {
      // ...
    });
  });
});
```

## Exercise: User Authentification

Write a function `login` that takes username, password, and callback as arguments. The function should check:

- if username equals “toto” and password equals “superSecure”

  - then, returns `null` as first argument and `“Success”` as a second argument in the callback

- otherwise

  - returns ` ”Invalid ``credentials” ` in the callback

Here is a starter

```js
// Using the login function
login(..., ..., function(...) {
    if (err) {

    } else {

    }
});
```

# Lab - Async - Await

In this unit we will learn about async/await. Async/await is a newest way in JS to handle asynchronous operations. Async/await is syntactic sugar of promises. It makes asynchronous code looks like synchronous code. Thus, it is easier to read and maintain.

An `async function` declaration creates an async function object. Each time an async function is called, it returns a new promise will be resolved with the value returned by the async function, or rejected with an exception uncaught within the async function.

Async functions can contain zero or more `await` expressions. Await expressions make promise-returning functions behave as though they're synchronous by suspending execution until the returned promise is fulfilled or rejected.

The resolved value of the promise is treated as the return value of the await expression.

To use `await` we need to declare the enclosing block of code as `async`. Here is an example:

```js
// async keyword
async function logBooks() {
  // here we can use await
}
```

```auto
async function logBooks() {
  const url = await doSomething();
  const res = await fetch(url);
  const data = await res.json();

  listOfBooks.push(data);

  console.log(listOfBooks);
}
```

### **Top-level async/await**

The most recent versions of Node.js added top-level async/await for ES6 modules. You need to add a property named `type` in the **package.json** with a value of `module` to use this feature.

```js
// package.json
{
    "type": "module"
}
```

Using top-level await in NodeJS, we can use await outside `async` block.

```js
// top-level async/await asynchronous example

const fs = require("fs").promises;

const filePath = "./file.txt";

// `async` before the parent function
try {
  // `await` before the async method
  const data = await fs.readFile(filePath, "utf-8");
  console.log(data);
  console.log("Done!");
} catch (error) {
  console.log("An error occurred...: ", error);
}
console.log("I'm the last line of the file!");
```

# Lab - Promises

In this unit we will learn about Promises in JavaScript. A promise is an _object_ representing the eventual completion or failure of an asynchronous operation. This like the recit that we get when order something from Mackdonald’s.

The promise object is like the receipt that we get when we order something from McDonald's. Later, we use our receipt to pick up the order.

Most of the time we use already-created promises, provided by other APIs. Let us focus first on using promises.

Promise is a simpler way of using callback to handle asynchronous code. Here is an example of a `compressFileAsync`.

First using callbacks:

```js
function successCallback(result) {
  console.log(`file ready at URL: ${result}`);
}

function failureCallback(error) {
  console.error(`Error compressing file: ${error}`);
}

function compressFileAsync(settings, function (result) {
  // successCallback
}, function (error) {
  // failureCallback
});
```

To compress a file

```js
createAudioFileAsync(settings, successCallback, failureCallback);
```

Promises allow us to call createAudioFileAsync using this way:

```js
createAudioFileAsync(settings).then(successCallback, failureCallback);
```

The only difference is that the callbacks for sucess and failure are **_attached_** to the main asynchronous function. This attachement is done using `then` (to get the success result) or `catch` (to get the failure result).

## Chaining

Callbacks nesting (callback hell) is harder to read and maintain.

```js
// example of callback hell
doSomething(function (result) {
  doSomethingElse(
    result,
    function (newResult) {
      doThirdThing(
        newResult,
        function (finalResult) {
          console.log(`Got the final result: ${finalResult}`);
        },
        failureCallback
      );
    },
    failureCallback
  );
}, failureCallback);
```

Promises provide a way to nest asynchronous function using `then` and `catch`, like this:

```js
const promise = doSomething();
const promise2 = promise.then(successCallback, failureCallback);
```

Or

```js
doSomething()
  .then(function (result) {
    return doSomethingElse(result);
  })
  .then(function (newResult) {
    return doThirdThing(newResult);
  })
  .then(function (finalResult) {
    console.log(`Got the final result: ${finalResult}`);
  })
  .catch(failureCallback);
```

Or using arrow function

```js
doSomething()
  .then((result) => doSomethingElse(result))
  .then((newResult) => doThirdThing(newResult))
  .then((finalResult) => {
    console.log(`Got the final result: ${finalResult}`);
  })
  .catch(failureCallback);
```

Each promise represents the completion of one asynchronous step in the chain.

The arguments to `then` are optional. The next promise in the chain get the return of the previous promise.

The `catch(failureCallback)` is short for `then(null, failureCallback)`.

The `doSomethingElse` and `doThirdThing` can return any value. If they return promises, that promise is first waited until it settles, and the next callback receives the fulfillment value, not the promise itself.

It is important to always return promises or values in `then` callbacks, even if the promise resolves to `undefined`.

## Promises Return

If the previous handler started a promise but did not return it, there's no way to track its settlement anymore, and the promise is said to be "floating".

Here is an example

```auto
doSomething()
  .then((url) => {
    // Missing `return` keyword in front of fetch(url).
    fetch(url);
  })
  .then((result) => {
    // result is undefined, because nothing is returned from the previous
    // handler. There's no way to know the return value of the fetch()
    // call anymore, or whether it succeeded at all.
  });
```

Here the right way

```auto
doSomething()
  .then((url) => {
    // `return` keyword added
    return fetch(url);
  })
  .then((result) => {
    // result is a Response object
  });
```

By returning the result of the `fetch` call (which is a promise), we can both track its completion and receive its value when it completes.

# Lab - NodeJS-1

- [ ] Complete the labs in the starter project z

## Starter Project

<https://github.com/Web-Interactive-Systems/lab-intro-nodejs>

# Backend APIs

In this unit we will learn about creating backend APIs in NodeJS.

## What is an API?

An API, or Application Programming Interface, is a set of rules and protocols that allows different applications or systems to communicate with each other. An API defines the ways and data formats that applications can use to request and exchange information. Here we will focus on web APIs.

## Types of Web APIs

There are two main web APIs **backend APIs and third-party APIs**.

1.  **Backend APIs:** These APIs are used to enable communication between the frontend (client-side) and the backend (server-side) of an application. They allow clients to request data or perform actions on the server.
2.  **Third-party APIs:** These are APIs provided by external services or platforms, allowing developers to access their functionality or data. For example, media APIs (like Twitter or Google) provide access to data and functionalities.

## Key Concepts of Web APIs

Some of the main concepts of web APIs are:

### Endpoints

APIs consist of endpoints, which are specific URLs that clients can interact with to perform certain actions or retrieve data. Each endpoint typically corresponds to a specific function or resource on the server.

### HTTP Methods

APIs use HTTP methods (such as GET, POST, PUT, DELETE) to specify the type of action the client wants to perform on the server. For example, GET is used to retrieve data, POST is used to submit data, PUT is used to update data, and DELETE is used to delete data.

### Request and Response

When a client makes a request to an API endpoint, it sends a request containing information such as the HTTP method, headers, and optional data (in the case of POST or PUT requests). The server then processes the request and sends back a response containing the requested data or indicating the outcome of the request (e.g., success or failure).

### Data Formats

APIs typically use data formats like JSON (JavaScript Object Notation) or XML (eXtensible Markup Language) to structure the data being exchanged between the client and server. JSON is the most commonly used format due to its simplicity and lightweight nature.

# Lab - NodeJS HTTP Server

In this unit will learn about a native module of NodeJS called `http`. The HTTP module facilitates the creation of a web server. The goal is to handle resquests/responses between a client and a server.

Keep in mind that the HTTP module of NodeJS offers low level APIs, making the process of building servers and APIs harder and slow. There are other frameworks with more capabilities for NodeJS servers, such as ExpressJS, Hapi, Fastify, and Koa. We will be using ExpressJS because is widely used.

## Prerequisites

- [ ] Basic knowledge of NodeJS and npm
- [ ] NodeJS installed on your machine
- [ ] A code editor (e.g. Visual Studio Code)

## Exercise 1: Project Setup

- [ ] Create an NPM project called `lab-nodejs-http`
- [ ] The project sould have a main file: `src/index.js`
- [ ] A script `start` to run `src/index.js` usin **nodemon**

## Exercise 2: Http Server

Http module is a core module of NodeJS. There is no need to install it.

- [ ] Explore the documentation of [http](https://nodejs.org/api/http.html) module.
- [ ] Import http
- [ ] Create a server listening on a 5000 port

```js
const server = http.createServer((req, res) => {
  // Request handling logic will be implemented here
});

server.listen(5000, () => {
  console.log("Server is running on port 5000...");
});
```

## Exercise 3: Handling HTTP Resquest

- [ ] Inside the request handler function (**`createServer`** callback), implement logic to handle different URLs requested by clients
- [ ] Use **`req.url`** to determine the URL requested by the client
  - [ ] home page: `url === '/'`
  - [ ] about page: `url === '/about'`
  - [ ] not found page: 404
- [ ] Use { 'content-type': 'text/html' }
- [ ] Return html content
- [ ] Depending on the requested URL, send an appropriate response using **`res.writeHead()`** and **`res.write()`** methods
- [ ] End the response with **`res.end()`**

## Exercise 4: Testing the Server

- [ ] Open your terminal or command prompt
- [ ] Start the server using npm command
- [ ] Open your web browser and navigate to [**`http://localhost:5000`**](http://localhost:5000)
- [ ] You should see your home page content
- [ ] Try accessing [**`http://localhost:5000/about`**](http://localhost:5000/about) to see the "about page" content
- [ ] Accessing any other URL to see the "page not found" content

# Lab - NodeJS ExpressJS Server

In this unit will learn about ExpressJS. ExpressJS is an HTTP server. The goal is to handle resquests/responses between a client and a server.

## Prerequisites

- [ ] Basic knowledge of NodeJS and npm
- [ ] NodeJS installed on your machine
- [ ] A code editor (e.g. Visual Studio Code)

## Exercise 1: Project Setup

- [ ] Create an NPM project called `lab-nodejs-express-http`
- [ ] The project sould have a main file: `src/index.js`
- [ ] Add a script `start` to run `src/index.js` using **nodemon**

## Exercise 2: HTTP Server

ExpressJS is not a core module of NodeJS. We need to install it.

- [ ] Explore the documentation of [Expressjs](https://expressjs.com/) module.
- [ ] Install Expressjs
- [ ] Import import Expressjs
- [ ] Create a server listening on a 5000 port by following the hello-world example:
  - [ ] <https://expressjs.com/en/starter/hello-world.html>

## Exercise 3: HTTP Request/Response

- [ ] Add implement logic to handle different GET URLs requested by clients
- [ ] Use **`app.get(...)`** to determine the URL requested by the client
  - [ ] home page: \`url === '/'\`
  - [ ] about page: \`url === '/about'\`
  - [ ] other pages → not found page: 404
- [ ] Return html content
- [ ] Depending on the requested URL, send an appropriate response
  - [ ] For `/` and `/about` return an http status of \`200\` in adition to the content
  - [ ] For `not found` return an http status of \`400\` in adition to the content

## Exercise 4: Testing the Server

- [ ] Open your terminal or command prompt
- [ ] Start the server using npm command
- [ ] Open your web browser and navigate to [**`http://localhost:5000`**](http://localhost:5000)**`/`**
- [ ] You should see your home page content
- [ ] Try accessing [**`http://localhost:5000/about`**](http://localhost:5000/about) to see the "about page" content
- [ ] Accessing any other URL to see the "page not found" content

# Lab - NodeJS ExpressJS HTML Files

In this unit will learn about serving HTML pages to the client using ExpressJS.

## Prerequisites

- [ ] Basic knowledge of NodeJS and npm
- [ ] NodeJS installed on your machine
- [ ] A code editor (e.g. Visual Studio Code)

## Exercise 1: Project Setup

- [ ] Create an NPM project called `lab-nodejs-express-html`
- [ ] The project sould have a main file: `src/index.js`
- [ ] Create folder called `pages` inside `src `folder
- [ ] Add a script `start` to run `src/index.js` using **nodemon**

## Exercise 2: HTTP Server

- [ ] Create a server listening on port 5000

## Exercise 3: HTTP Request/Response

- [ ] Add `index.html` and `about.html` and `400.html` pages with some content inside the folder `pages`
- [ ] Add implement logic to handle different GET URLs requested by clients into your server
- [ ] Use **`app.get(...)`** to determine the URLs
- [ ] Use the code below to send the appropriate file to the client depending on the URL

```js
// for `/` URL, we serve the index.html

res.sendFile(path.resolve(__dirname, "./pages/index.html"));
```

## Exercise 4: Testing the Server

- [ ] Open your terminal or command prompt
- [ ] Start the server using npm command
- [ ] Open your web browser and navigate to [**`http://localhost:5000`**](http://localhost:5000)**`/`**
- [ ] You should see your home page content
- [ ] Try accessing [**`http://localhost:5000/about`**](http://localhost:5000/about) to see the "about page" content
- [ ] Accessing any other URL to see the "page not found" content

# Lab - NodeJS ExpressJS JSON

In this unit will learn about serving JSON data to the client using ExpressJS.

JSON is the widely used data format that is exchanged between clients and servers.

## Prerequisites

- [ ] Basic knowledge of NodeJS and npm
- [ ] NodeJS installed on your machine
- [ ] A code editor (e.g. Visual Studio Code)

## Exercise 1: Project Setup

- [ ] Create an NPM Project `lab-nodejs-express-json` `src/index.js` and `start` script

## Exercise 2: HTTP Server

- [ ] Create a server listening on port 5000

## Exercise 3: HTTP Request/Response

- [ ] Add implement logic to handle a GET `/dep` URL requested by clients
- [ ] For the response, read and return the **_dependencies_** of the file `package.json`

## Exercise 4: Testing the Server

# Lab - ExpressJS-1

- [ ] Complete the labs in the starter project

## Starter Project

<https://github.com/Web-Interactive-Systems/lab-intro-nodejs-expressjs-1>

# Understand URLs and Routes

Modern apps manage different data and resources. APIs resources are often accessed using unique URLs. For example, we can have these URLs

- api/orders
- api/products
- …

### URL Path

A URL is an address that we enter into a client, like a browser, to locate a specific resource on the server. Knowing how the URLs works is important to organize APIs.

## Example of URL

```bash
http://localhost:5000/products/1?page=1&pageSize=20
```

The URL is follows a specific format:

```bash
scheme:[//authority]path[?query][#fragment]
```

| URL Part  | Example              | Explanation                                                                                                |
| --------- | -------------------- | ---------------------------------------------------------------------------------------------------------- |
| Scheme    | `https`              | The protocol used, such as `http`, `https`, `ftp`, `irc`, or `file`.                                       |
| Authority | `amazon.com`         | Consists of optional user info and a host, which is usually a domain name.                                 |
| Path      | `/products/1`        | Zero to many segments separated by a slash (`/`), specifying the resources.                                |
| Query     | `page=1&pageSize=20` | Optional part defined after the `?` character, consisting of parameter/value pairs to filter data further. |
| Fragment  | `sort=asc`           | Helps you be even more specific, such as sorting the data in a particular order.                           |

## HTTP Handlers

ExpressJS is a web framework that helps create HTTP APIs. ExpressJS helps create handlers to manage http requests/responses. Here is an example of code that handles HTTP requests for the URL `/products/1`:

```js
app.get("/products/:id", (req, res) => {
  // This the handler of this GET request `req.params.id`
});
```

The format of the handler is `app.<method>(<route>, <callback_handler>)`. The request for the route /products/1 with the GET method runs the code in the function which has access to the incoming request (req) and returns the response (res).

Another way to write the handler is:

```js
// callback_handler
const routeHandler = (incomingRequest, outgoingResponse) => {
  // This the handler of this GET request `incomingRequest.params.id`
};

app.get("/products/:id", routeHandler);
```

## Incoming Data

Sending data is an important part of HTTP. Data can be sent in three main ways in an HTTP request in several ways.

| Data            | Location                                                                     | Explanation                                                                                                                                                                                   |
| --------------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Route parameter | `/products/:id`, where `:id` is the parameter                                | Route parameters are part of the URL.A route can have multiple parameters.They are used to identify a specific resources on the server.                                                       |
| Query parameter | `/products?page=1&pageSize=20`, where `?page=1&pageSize=20` is the parameter | Query parameters are part of the URL.A route can have multiple query parameters.They are used to filter data.                                                                                 |
| Request body    | `POST /products`                                                             | The request body is part of the HTTP request.It is used to send data to the API. The HTTP header indicates to the API the type of data, such as text, JSON, or binary (using _content-type_). |

## URL methods (Verbs)

Incoming data usually matches the CRUD methods based on the purpose of the action:

| Action | Method | Data Location              |
| ------ | ------ | -------------------------- |
| Create | POST   | Request body               |
| Read   | GET    | Route and query parameters |
| Update | PUT    | Request body               |
| Delete | DELETE | Route and query parameters |

## **Route parameter example with req.params**

If the request URL is `/products/3`. The Express route to handle this request is:

```js
// example 1
app.get("/products/:id", (req, res) => {
  // Notice req.params.id
  const id = req.params.id;

  // ...
});

// example 2
app.get("/products/:toto", (req, res) => {
  // Notice req.params.toto
  const id = req.params.toto;

  // ...
});
```

## **Query string example with req.query**

If the request URL is `/products?page=1&pageSize=5`. The Express route to handle this request is:

```js
app.get("/products", (req, res) => {
  // Notice req.query.page
  const page = req.query.page;
  // Notice req.query.pageSize
  const pageSize = req.query.pageSize;

  // ...
});
```

## **Request body example with req.body**

If the request URL is `/products` and the request body is `{ "name": "Product 1" }`. The Express route to handle this request is:

```js
app.post("/products", (req, res) => {
  // Notice req.body.name
  const name = req.body.name;

  // ...
});

// This require an helper from ExpressJS that parses JSON data in the request
```

# Understand MVC for Web APIs

In this unit we will learn about the Model-View-Controller (MVC) pattern. MVC is a design pattern commonly used in software development, including web development, to separate concerns and organize code into small, well defined, components. In the context of NodeJS, the MVC pattern is often used in frameworks like ExpressJS to build scalable and maintainable APIs.

![{width=auto,height=auto}](attachments/node-mvc.png)

### Model

The model represents the application's data. It interacts with the database or any other data source to perform CRUD (Create, Read, Update, Delete) operations and encapsulates the logic for manipulating data. In Node.js, models are typically implemented using Object-Relational Mapping (ORM) libraries like Mongoose for MongoDB or Sequelize for SQL databases.

## View

The view is responsible for rendering the user interface and presenting data to the user. It receives data from the controller and generates HTML, JSON, or other types of responses to be sent to the client. In Node.js, views are often implemented using template engines like EJS, Handlebars, or Pug, which allow developers to generate dynamic HTML content by embedding data and logic into templates.

## Controller

The controller acts as an intermediary between the model and the view. It receives input from the client, invokes the appropriate methods on the model to perform the necessary operations, and passes the resulting data to the view for rendering. Controllers handle incoming HTTP requests, route them to the appropriate actions, and orchestrate the flow of data within the application. In Node.js, controllers are implemented as middleware functions in Express.js routes.

## Example of Poeple API Using MVC

In this example the view is a JSON data that is returned to the client. Modern approaches use JSON to exchange data between client and server.

**Database**

```js
// db.js
const people = [
  { id: 1, name: "john" },
  { id: 2, name: "peter" },
  { id: 3, name: "susan" },
  { id: 4, name: "anna" },
  { id: 5, name: "emma" },
];
module.exports = { people };
```

**Models**

```js
// model.js
import { people } from "./db.js";

export const getById = (id) => {
  return people.find((id) => id === id);
};

export const create = (data) => {
  data.id = Math.random();
  people.push(data);

  return data;
};

// ...
```

**Controllers**

```js
// controller.js

import { findById, create } from "./model.js";

const getPeopleById = (req, res) => {
  const { id } = req.body;

  const people = getById(id);

  res.status(200).json({ success: true, data: people });
};

const createPeople = (req, res) => {
  const { name } = req.body;

  const people = create({ name });

  res.status(200).json({ success: true, data: people });
};

// ...
```

**Routes**

```js
// routes
import express from "express";

import { getPeopleById, createPeople } from "./controller.js";

const router = express.Router();

router.route("/:id").get(getPeopleById);
router.route("/create").post(createPeople);

module.exports = router;
```

**Server**

```js
// server.js
import express from "express";

import peopleApi from "./routes.js";

const app = express();

// parse form data
app.use(express.urlencoded({ extended: false }));
// parse json
app.use(express.json());

app.use("/api/people", peopleApi);

app.listen(5000, () => {
  console.log("Server is listening on port 5000....");
});
```

# NodeJS APIs Middlewares

In this unit we will learn about processing requests. Sometimes, when we have an HTTP request, we might need to process it. For example, it is common to process requests to authenticate users, log information about requests, add new information to the responses, etc.

Here is a logger example:

```js
const logger = (req, res, next) => {
  const method = req.method;
  const url = req.url;
  const time = new Date().getFullYear();

  console.log(method, url, time);

  next(); // a callback
};
```

This logger will get a request and log method, url and timestamp in the console.

## Handling Requests

Handling a request is a series of steps. For example, if the user needs to be logged in to access a resource, the steps might look like this:

Preprocessing: to determine that the user sent the proper credentials (optional)

Processing: talk to some kind of data source, like a database or an API endpoint

Postprocessing: run code after the request is complete (optional)

ExpressJS works using this pattern, and it is known as middleware.

## ExpressJS Middleware

A middleware is an interceptor. It gets the request, do the processing, and chain to other middlewares.

```js
//  req => middleware => res
```

ExpressJS middlewares are implemented using the `use` function.

```js
app.use((req, res, next) => {});
```

- req: is the request
- res: is the response
- next: is a callback to chaine to other middlewares

If the `next()` function isn't called, processing of the request stops at the current middlewares.

## Using A Middleware

```js
// a middleware at the beginning
app.use((req, res, next) => {
  // Pre request
});

app.get("/protected-resource", () => {
  // Handle the actual request
});

// another middleware
app.use((req, res, next) => {
  // Post request
});

app.get("/login", () => {});
```

To use, for example, the logger middleware defined above,

```js
// middleware
app.use(logger);

// ...
```

# Lab - NodeJS CRUD APIs

Using the MVC approach that we have seen in [[/notes/Understand MVC for Web APIs]], write a small CRUD APIs for a given resources of your choice, this could be a todos, pets, words, anything of your interest.

The goal is to have the following for your API

- db.js (for your local db)
- models.js
- controllers.js
- routes.js
- server.js
- use URLs parameters, query parameters, and body parameters

# NodeJS and Postgres DB

In this unit, we will learn how to use NodeJS with a PostgreSQL database using the Supabase client library. Supabase provides a fully functionning backend on the top of PostgreSQL databases easily. It also provides a set of tools and libraries to interact with the databases.

## Prerequisites

- [ ] Basic knowledge of NodeJS and npm
- [ ] NodeJS installed on your machine
- [ ] A code editor (e.g. Visual Studio Code)

## Exercise 1: Project Setup

- [ ] Create an NPM Project `lab-nodejs-supabase,` `src/index.js` and `start` script

## Exercise 2: Supabase Cloud

Supabase is open source and can be installed in local machine. However, we will use their free cloud solution.

- [ ] Learn more about supabse <https://supabase.com/>
- [ ] Use your github account to create a free account on supabase
- [ ] Create a table on supabase using the dashboard
- [ ] Add some data to the table you have created

## Exercise 3: Supabase client

Now, we will use supabase JS client to communicate with the database from our NodeJS project.

- [ ] Install @supabase/supabase-js
- [ ] Add a client to your code

## More

- <https://supabase.com/docs/guides/self-hosting/docker>

# Lab - Middleware

The objective of this lab is to practice implementing an authentication middleware using Express.js. This middleware will use JWT to verify tokens from the request headers and populate the **`req.user`** object with user information if authentication is successful.

## Prerequisites

- [ ] Basic knowledge of NodeJS and npm
- [ ] NodeJS installed on your machine
- [ ] A code editor (e.g. Visual Studio Code)

## Exercise 1: Project Setup

- [ ] Create an NPM Project `lab-nodejs-express-json` `src/index.js` and `start` script

## Exercise 2: HTTP Server

- [ ] Create a server listening on port 5000

## Exercise 2: JWT

- [ ] Explore the documentation of [JWT](https://jwt.io/)
- [ ] Install jwt for nodejs (jsonwebtoken)

## Exercise 3: Middleware

- [ ] Complete the following middleware to authoticate the use using Bearer authorization

```js
// authenticationMiddleware.js
const jwt = require('jsonwebtoken');
const { UnauthenticatedError } = require('../errors');

const authenticationMiddleware = async (req, res, next) => {
    const authHeader = req.headers.authorization;

    if (...) {
        throw new UnauthenticatedError('No token provided');
    }

    const token = authHeader.split(' ')[1];

    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        const { id, username } = decoded;

       // ....

    } catch (error) {
        throw new UnauthenticatedError('Not authorized to access this route');
    }
};
```

## Exercise 4: HTTP Server

- [ ] Create an http server with
  - [ ] \`login\` route
  - [ ] a protected \`dashboard\` route, meaning accessible only if authentication
- [ ] Add the middleware to the server

## Exercise 5: Testing the Server

# Lab - ExpressJS-2

- [ ] Complete the labs in the starter project

## Starter Project

[https://github.com/Web-Interactive-Systems/lab-intro-nodejs-expressjs-2](https://github.com/Web-Interactive-Systems/lab-intro-nodejs-expressjs-2)

# NodeJS WebSocket

The need for real-time web apps has increased in the last decade. HTTP communication between a client and browser can qualified as unidirectional. When a user interacts with a web app, the client (browser) always triggers communication to a server. A client sends a request for a web page and waits for a response. This unidirectional communication is unsuitable for real-time when both a client and a server must send and receive data to each other at the same time.

Like HTTP, socket technology has two parts: a client and a server.

## Polling

One technique to remediate the unidirectionality of HTTP is polling when the browser polls data from a server at regular intervals. However, polling can be insufficient because of the HTTP traffic involved.

    function pollData() {
       // ...
    }

    setTimeout(pollData, 5000);

## Bidirectional Channel

WebSocket protocol enables an efficient bidirectional communication channel. It keeps an open connection between a server and a client.

## Advantages of WebSocket

- Bidirectional communication with true concurrency
- Low latency
- Low bandwidth
- Works over TCP (uses HTTP only during handshake)
- Supports most browsers including mobile

## Initializing Connection

WebSocket connection requires a URL to establish a connection with the server.

    // unsecure connection
    const ws = new WebSocket('ws:localhost:5000')

    // secure connection
    const wss = new WebSocket('wss:localhost:5000')

## Listening for Events

Once a connection is established, webSocket (ws) can listen for events. Events that ws fires are:

- open: When a connection with ws is opened
- message: When data is received through ws
- error: When the connection is closed due to an error
- close: When the connection is closed

Listening for these events can be done in the same manner as DOM elements events: either using on `ws.on${event_name}` or `ws.addEventListener(${event_name})`

    // These are equivalent

    ws.addEventListener("error", (event) => {});

    ws.onerror = (event) => {};

## Sending Data to Server

WebSocket offers the \`send\` method to send data to the server. Data can be text, Blob, or ArrayBuffer.

However, because establishing a connection is asynchronous and prone to failure, we should ensure sending data only when the connection has opened.

    ws.onopen = (event) => {
      const msg = "A text message to the server!"
      ws.send(msg);
    }

Interestingly, `ws` can communicate using JSON, by encoding it into a string (JSON.stringify(json_object)) and parsing it as JSON (JSON.parse(json_string)).

## WebSocket Frameworks

Like modern web frameworks, there are a number of frameworks that facilitate working with WebSocket. SocketIO has a huge user base.

# Lab - Mini ChatGPT

We will use socketIO to build a local-first (offline) conversational application similar to ChatGPT.

## Starter Project

<https://github.com/Web-Interactive-Systems/lab-mini-gpt-starter>
