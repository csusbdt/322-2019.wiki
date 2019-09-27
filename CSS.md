__How to change css rules based on screen width.__
* On a PC, resize browser window to see 'hi' change between green and red.
* On a phone, verify that 'hi' is red.
~~~
<html>
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body { color: green; }
    @media screen and (max-width: 600px) {
      body { color: red; }
    }
  </style>
<head>
<body>hi</body>
</html>
~~~
See [What is The Viewport?](https://www.w3schools.com/css/css_rwd_viewport.asp) and
[CSS @media Rule](https://www.w3schools.com/cssref/css3_pr_mediaquery.asp).


