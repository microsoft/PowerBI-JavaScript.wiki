As you may have read from the [Embed Configuration Details](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Embed-Configuration-Details) page, there are report specific setting such as `filterPaneEnabled` or `navContentPaneEnabled` which can be set at load time.

They can also be changed dynamically.

Example:
```javascript
const newSettings = {
  navContentPaneEnabled: true,
  filterPaneEnabled: false
};

report.updateSettings(newSettings)
  .catch(error => { ... });
```