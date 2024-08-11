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