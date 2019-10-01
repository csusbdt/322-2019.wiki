__How to change css rules based on screen width.__
* On a PC, resize browser window to see background change between green and red.
* On a phone, verify that background is red.
* On a phone, remove the meta tag and verify that background is green.
~~~
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body { background-color: green; }
    @media screen and (max-width: 600px) {
      body { background-color: red; }
    }
  </style>
<head>
<body></body>
</html>
~~~
See [What is The Viewport?](https://www.w3schools.com/css/css_rwd_viewport.asp) and
[CSS @media Rule](https://www.w3schools.com/cssref/css3_pr_mediaquery.asp).

__How to center something__
~~~
<div style="text-align: center">
  <div style="width: 250px; display: inline-block">
    Now is the time for all good men to come to come to the aid of their party.
  </div>
</div>
~~~
For images, replace the inner div with an img element,
and there is no need to declare as inline-block.
See [How to center things with style in CSS](https://www.freecodecamp.org/news/how-to-center-things-with-style-in-css-dc87b7542689/).


