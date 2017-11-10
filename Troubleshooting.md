## Nothing works

1. Make sure you have the latest [node.js](https://nodejs.org) installed
1. Make sure you've installed `WS-CLI` globally via `npm i -g waffle-server-import-cli`
1. Try to update current version if you already had one 
  - `npm uninstall -g waffle-server-import-cli`
  - `npm install -g waffle-server-import-cli`
1. Check your [ssh key](https://github.com/Gapminder/waffle-server-import-cli#ssh-key). It is required for working with github

## Common errors

### Сhange your WS-CLI version from x.x.x to y.y.y

```
* ERROR:  Please, change your WS-CLI version from x.x.x to y.y.y
```

*Solution:*

Try to update current version of WS-CLI:
 - `npm update -g waffle-server-import-cli`

or

 - `npm uninstall -g waffle-server-import-cli`
 - `npm install -g waffle-server-import-cli`