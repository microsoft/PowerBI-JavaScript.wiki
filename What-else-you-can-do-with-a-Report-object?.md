## Reload a report
The code below assumes element with id `myReport` already contains an embedded report:

```javascript
var element = document.getElementById('#myReport');
var report = powerbi.get(element);

report.reload()
  .catch(error => { ... });
```

## Print a report
The code below assumes element with id `myReport` already contains an embedded report:

```javascript
var element = document.getElementById('#myReport');
var report = powerbi.get(element);

report.print()
  .catch(error => { ... });
```

