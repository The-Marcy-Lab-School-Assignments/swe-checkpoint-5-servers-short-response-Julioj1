# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:** A server is code that listens for incoming requests inspects them, and constructs responses. Your server will receive an HTTP request and sending back a JSON response `http.createServer()` takes a request listener — a callback function that is called once for every incoming request. Every single request your server receives, no matter the URL or method, will invoke this callback. The first argument to the callback — conventionally named req — is an object containing everything about the incoming request.

The three most **important** properties are:

```js
const server = http.createServer((req, res) => {
  console.log(req.method); // 'GET', 'POST', 'PATCH', 'DELETE', etc.
  console.log(req.url); // '/api/users', '/api/posts/3', etc.
  console.log(req.headers); // { host: 'localhost:8080', accept: '*/*', ... }

  //...
});
```

`req.method` — the HTTP method of the request

`req.url` — the path portion of the URL (everything after the host and port)

`req.headers` — an object of all request headers

The second argument — `res` — is how you send a response back to the client. It has two key methods:

`res.writeHead(statusCode, headers)` — sets the status code and response headers. Must be called before res.end().

`res.end(body)` — sends the response body and closes the connection. The body must be a string or Buffer.

```js
const server = http.createServer((req, res) => {
  // Set status 200 and Content-Type header
  res.writeHead(200, { "Content-Type": "application/json" });

  // Send the body — must be a string, so JSON.stringify() the data
  const responseBody = JSON.stringify({ message: "success", data: [1, 2, 3] });
  res.end(responseBody);
});
```

**What happens if you call res.end() twice for the same request?**

Node will throw an error: Error: write after end. Once you've called `res.end()`, the response is closed — you can't write to it again. To help prevent this you should use return.

```js
if (!found) {
  res.writeHead(404, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ error: "Not found" }));
  return; // ← stop here, don't fall through to the next res.end()

  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify(found));
}
```

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:** When a server receives an HTTP request, it can do more than just send back a response. Often, the server will perform a number of server-side actions before a response is sent.

It differs from a regular controller because we use app.use to register the middleware wich means the function is invoked for all endpoint. Also we use `next()` instead of `res.send()`. `next()` invokes the next **middleware** / **controller** registered to handle the current request.

Here is an example of a **middleware**:

```js
// Middleware function for logging route requests
const logRoutes = (req, res, next) => {
  const time = new Date().toLocaleString();
  console.log(`${req.method}: ${req.originalUrl} - ${time}`);
  next(); // Passes the request to the next middleware/controller
};
// Register the logRoutes middleware globally to log all requests
app.use(logRoutes);

// Other endpoints and controllers
```

- We first create the logRoutes function to print out information about the request

- At the end, we invoke `next()`, passing along the request to one of our controllers to send a response.

- We register logRoutes using `app.use()` which causes it to be invoked for ALL endpoints.

Middleware should be defined before controllers to ensure that it is invoked before the response is sent to the client.

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:** It's unsafe to call a third-party API directly from front-end JavaScript because anyone can inspect your page, check the network tab, and see your API key. If they get your key, they can use it and hit the API's rate limits. The proxy server strategy, is when the client makes a request to your server, the server uses the API key to communicates with the third party API in the background gets the data and sends that data back to the client. The client never sees the API key or knows what's happening behind the scenes.

Environment variables are sensitive data, in this case the API key - the **dotenv package** loads them from the `.env` file, you add `.env` to `.gitignore` so it does not get pushed to github and then you access them in Node using process.ENV.<variableName>.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

Checking the method there has to be a `PATCH` method if there is any typing mistakes express won't match the correct method and it will fall under the `404` status code.

Checking the path, the path in this case should be `/api/bookmarks/:id` if the path is not correct then the final URL would be incorrect and fall under the `404` status code as well.

If there is a middleware declared before but is not invoking `next()` then the route never runs.

Is the id being captured correctly? if you are not using `req.params` to get the id or not using the `Number(id)` it could also break the code.
