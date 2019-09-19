To experiment with the topics presented in this course,
you may want to run a web server on your computer.
There are many ways to do this and you are free in
this course to do it any way you wish.  If you want to
know how I do it, here are the steps.

1) Install nodejs if not already installed.

2) Run __npm install express__

3) Create file _webserver.js_ with the following contents.
~~~
var express = require('express');
var server  = express();
server.use('/', express.static(__dirname + '/'));
server.listen(9999);
~~~

4) Run server with __node webserver.js__

5) Create file _index.html_ with some html content.

6) Test by going to http://localhost:9999/index.html or simply http://localhost:9999/
