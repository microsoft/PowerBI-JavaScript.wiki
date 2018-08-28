To get a list of visuals in a specific page, use the getVisuals async method on Page object.

```javascript
page.getVisuals().then(function(visuals) {
  ...
});
```

Example: get a list of visuals on the first page:

```javascript
report.getPages()
  .then(function (pages) {
    // Retrieve first page.
    var firstPage = pages[0];
 
    firstPage.getVisuals()
      .then(function (visuals) {
        console.log(visuals);
      })
  })
```


# Limitations

- Get visuals doesn't work if the report is not rendered. To call getVisuals API, you need to listen on "rendered" event before.
