As you may have read from the [Embed Configuration Details](https://github.com/Microsoft/PowerBI-JavaScript/wiki/Embed-Configuration-Details) page, there are report-specific settings such as `filterPaneEnabled` and `navContentPaneEnabled` that can be set at load time. They can also be changed dynamically, as in the following example:

```javascript
const newSettings = {
  panes: {
    filters :{
      visible: false
    },
    pageNavigation:{
      visible: true
    }
  }
};

report.updateSettings(newSettings)
  .catch(error => { ... });
```