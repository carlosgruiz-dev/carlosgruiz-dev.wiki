## Embed a base64 image

- in HTML
  ```html
  <img alt="Embedded Image" src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADIA..." />
  ```

- in CSS
  ```css
  div.image {
    width:100px;
    height:100px;
    background-image:url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADIA...);
  }
  ```

## Redirect

```html
<!DOCTYPE HTML>
<html lang="en-US">
    <head>
        <meta charset="UTF-8">
        <meta http-equiv="refresh" content="0; url=http://example.com">
        <script type="text/javascript">
            window.location.href = "http://example.com"
        </script>
        <title>Page Redirection</title>
    </head>
    <body>
        <!-- Note: don't tell people to `click` the link, just tell them that it is a link. -->
        If you are not redirected automatically, follow this <a href='http://example.com'>link to example</a>.
    </body>
</html>
```

[source](https://stackoverflow.com/a/5411601) 
[alternatives](https://css-tricks.com/redirect-web-page/)