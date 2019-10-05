## Web
1 - [Populating the page: how browsers work, MDN](https://developer.mozilla.org/en-US/docs/Web/Performance/Populating_the_page:_how_browsers_work)

## design mode

First way
```
document.designMode = 'on'
```

Second way
```js
document.querySelectorAll('*').forEach(e => e.contentEditable = 'true');
```

Third way
```
document.body.setAttribute('contenteditable', true);
```

References:
[1]: [Document.designMode - Web APIs | MDN](https://developer.mozilla.org/en-US/docs/Web/API/Document/designMode)