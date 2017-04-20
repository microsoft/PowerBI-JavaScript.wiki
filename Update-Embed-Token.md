## setAccessToken
setAccessToken can be used to update underlying Embed token without reloading the embedded report.
It can be used for example if Token is expired or near expiry.

### Usage Example

```javascript
report.setAccessToken("eyJ0eXAiOiJKV1Qi..00YU")
  .catch(error => { ... });
```

## getAccessToken
getAccessToken returns the current embed token.

### Usage Example

```javascript
var token = report.getAccessToken();
```
