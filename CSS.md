How to change css rules based on screen width.<br>
On a PC, resize browser window to see effect.<br>
On a phone, verify that 'hi' is red.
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
