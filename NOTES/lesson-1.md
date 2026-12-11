# Introduction to Node.js

* **Open-source, server-side** JavaScript runtime.
* Allows you to run **JavaScript on your machine or servers.**
* Built on the **V8 JavaScript engine** for speed.
* **Robust ecosystem with npm** (means Node.js has a large collection of ready-made packages and tools that developers can use in their projects.)

# Open Source?

Open-source means that the **source code of Node.js is publicly available.**

Anyone can:
* **View:** You can see how Node.js is built under the hood.
* **Modify:** If you want to customize or improve Node.js, you can do it.
* **Contribute:** Developers around the world actively contribute to improving Node.js.

# Cross-Platform?

Cross-platform means Node.js can **run on multiple operating systems** without needing major changes.

Supported platforms:
* **Windows**
* **macOS**
* **Linux**

# JavaScript Runtime Environment?

JavaScript runtime environment refers to the **environment where your JavaScript code runs.**

**In browsers:** JavaScript typically runs in the browser (like Chrome or Firefox) to handle frontend tasks.

**With Node.js:**
Node.js allows JavaScript to **run outside the browser, on the server.**
It provides tools to interact with the system, like:
* **File system** (Read, create, update and delete files.).
* **Network** (handle HTTP requests).
* **Database** (connect to databases like MongoDB or MySQL).

# Why is Node.js Special as a Runtime?

### V8 Engine:
Node.js uses **Google Chrome's V8 engine** to compile JavaScript into machine code, making it lightning-fast.

### Built-in APIs:
Node.js comes with **built-in APIs** (like fs for file systems or http for servers) so you can build powerful applications without extra libraries.

Node.js provides built-in modules that help us perform different tasks without installing extra packages.

Examples:
- fs – Used to work with files.
- http – Used to create HTTP servers.
- path – Used to work with file and folder paths.

# Why Do We Need Node.js?

### Single Language for Full Stack Development:
* Developers can use JavaScript for both frontend and backend, reducing complexity.
* For example, a **MERN stack project** (MongoDB, Express, React, Node).

### High Performance:
* Thanks to the V8 engine, Node.js is super fast.
* It can handle thousands of simultaneous connections with ease.

### Event-Driven and Non-Blocking I/O:

- Node.js uses an **event-driven and non-blocking approach** to handle multiple operations efficiently.
- It does not wait for one operation to finish before handling other tasks.

**Example:**

Suppose a server needs to read a file.

- Node.js starts reading the file.
- Instead of waiting for the file to be read, it continues handling other requests.
- When the file reading is completed, its callback function executes and processes the file data.

**In simple words:**

- **Non-Blocking I/O:** Node.js does not wait; it continues doing other tasks.
- **Event-Driven:** When an operation is completed, its related callback function executes.

### Scalable for Modern Applications:
Scalable means an application can handle more users and requests as it grows.

Ideal for real-time applications like chat apps, streaming platforms, or online games.

# Is it a Language or a Framework?

Node.js is not a programming language or a framework, but rather a JavaScript runtime environment that allows developers to run JavaScript outside of a browser

# What is a Server?
A server is a computer or system that receives requests from clients and sends responses back.

In simple words, a server provides data or services to other computers and applications.
### Real-Life Example
Suppose you open an online shopping website and search for a product.
1. You search for a product on the website.
2. Your browser sends a request to the server.
3. The server finds the product information.
4. The server sends a response.
5. Your browser displays the product.

## Important Terms

| Term | Meaning |
|---|---|
| Client | A device or application that sends a request. |
| Server | A system that receives requests and sends responses. |
| Request | A message sent by the client to the server. |
| Response | An answer sent by the server to the client. |
| Database | A place where application data is stored. |

## Client-Server Communication

Client → Request → Server

Client ← Response ← Server


## JavaScript vs Node.js

| JavaScript in Browser | Node.js |
|---|---|
| Runs inside a browser | Runs outside a browser |
| Mainly used for frontend | Commonly used for backend |
| Can access the DOM | Does not directly provide browser DOM |
| Uses `document` and `window` | Uses Node.js APIs |
| Handles UI events | Can create servers |

**Example:**

JavaScript in Browser:
```js
console.log("Hello Browser");
```

JavaScript in Node.js:
```js
console.log("Hello Node.js");
```

Both use JavaScript, but they run in different environments.

## How Does Node.js Work?

Node.js uses different components to run JavaScript code and handle asynchronous tasks.

### 1. V8 Engine

- V8 is a JavaScript engine developed by Google.
- It converts JavaScript code into machine code and executes it.
- Node.js uses V8 to run JavaScript code.

### 2. Libuv

- Libuv is a library used by Node.js.
- It handles asynchronous operations.
- It provides the Event Loop and Thread Pool.
- It helps Node.js perform tasks without blocking JavaScript execution.

### 3. Event Loop

- The Event Loop manages asynchronous tasks.
- It checks when asynchronous operations are completed.
- It helps Node.js handle other tasks while waiting for asynchronous operations.

### Quick Revision

| Component | Work |
|---|---|
| V8 Engine | Executes JavaScript code |
| Libuv | Handles asynchronous operations |
| Event Loop | Manages asynchronous tasks |

<h1 align="center">last important</h1>

# Why Do We Use Node.js?

There are different reasons for using Node.js:

1. **Backend Development:** To build server-side applications.
2. **API Development:** To create APIs.
3. **Database Connection:** To connect databases such as MongoDB and MySQL.
4. **File Handling:** To create, read, update, and delete files.
5. **Real-time Applications:** To build chat applications and live notifications.
6. **Full-stack Development:** To develop both frontend and backend applications using JavaScript.

# Features of Node.js

- **Asynchronous:** Handles multiple operations efficiently.
- **Non-blocking:** The entire server does not get blocked while waiting for one operation to complete.
- **Single-threaded:** Uses a single main thread for JavaScript execution.
- **Fast Execution:** Built on Google Chrome's V8 JavaScript engine.
- **Event-driven:** Handles operations through events.
- **Cross-platform:** Works on Windows, Linux, and macOS.
- **Scalable:** Can handle multiple client requests efficiently.
- **Open-source:** Free to use, and its source code is publicly available.

# Node.js Architecture

Node.js architecture explains how Node.js receives requests, executes JavaScript code and handles asynchronous operations.

1. **V8 Engine:** Executes JavaScript code.
2. **Call Stack:** Executes JavaScript functions.
3. **Event Loop:** Helps manage asynchronous operations.
4. **Callback Queue:** Holds ready-to-execute callbacks until they can be processed.
5. **libuv:** A library used by Node.js to handle asynchronous operations. It provides the Event Loop and Thread Pool functionality.
6. **Thread Pool:** Handles certain background tasks.

# Node.js Installation

Node.js installation means downloading and setting up Node.js on our computer so that we can execute JavaScript outside the browser.

## Verify Node.js Installation

After installing Node.js, we can check whether Node.js and npm are successfully installed.

**1. Check Node.js Version**

```bash
node -v
```

Example output: `v22.15.0`

**2. Check npm Version**

```bash
npm -v
```

Example output: `10.9.2`

If the versions are displayed, it means both have been successfully installed.

## What Is npm?

- npm stands for **Node Package Manager**.
- It is used to install and manage packages in Node.js projects.
- It helps developers use ready-made code instead of writing everything from scratch.

## Node.js vs NPM

| **Node.js** | **NPM** |
|---|---|
| JavaScript runtime. | Package manager. |
| Runs JavaScript code. | Installs packages. |
| Used for backend development. | Manages project dependencies. |
| Can create servers. | Can install libraries. |

**Dependencies:** Packages or libraries that a project needs to work properly.

NPM helps install, update, remove and manage these dependencies.

## Important Commands

- `node -v` — Check Node.js version.
- `npm -v` — Check npm version.
- `node index.js` — Execute a JavaScript file.
- `node` — Open Node.js REPL to run JavaScript commands directly.
- `Ctrl + C` — Stop a running process or exit REPL.

# Node.js REPL and CLI

Node.js provides two ways to run JavaScript code:

1. REPL 2. CLI

### What Is REPL?

REPL stands for **Read-Eval-Print-Loop**.

It allows us to write and execute JavaScript commands directly in the terminal without creating a JavaScript file.

- **Read:** Reads the JavaScript code you enter.
- **Evaluate:** Executes the code.
- **Print:** Displays the result.
- **Loop:** Waits for the next command.

**Example:**

Open your terminal or CMD and type:
```bash
node
```

Now you are inside the Node.js REPL.

Write JavaScript code:
```bash
2 + 3
```

Output:5

### Exit REPL

To exit REPL, type:
```bash
.exit
```
Or press Ctrl + C twice.

## What is CLI?

CLI stands for **Command Line Interface**.

- It allows users to interact with a computer or program using commands in a terminal.
- In Node.js, we use CLI commands to execute JavaScript files and perform different tasks.

**Example**

First, create a JavaScript file named `app.js`.

Write the following code:
```bash
console.log("Hello World");
```

Now run this command in the terminal:
```bash
node app.js
```

Output: Hello World

## Important Node.js CLI Commands

1. **`node`** — Opens REPL.
2. **`node -v`** — Checks Node.js version.
3. **`npm -v`** — Checks npm version.
4. **`node index.js`** — Executes a JavaScript file.
5. **`node --help`** — Displays Node.js help.
6. **`node --watch index.js`** — Automatically restarts the program when files change.

## Difference Between REPL and CLI

| REPL | CLI |
|---|---|
| Stands for Read, Evaluate, Print, Loop. | Stands for Command Line Interface. |
| Executes JavaScript code directly. | Runs JavaScript files using commands. |
| No need to create a file. | Usually works with files and commands. |
| Useful for quick testing. | Useful for running applications and scripts. |