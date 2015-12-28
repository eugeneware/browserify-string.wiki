Welcome to the `browserify-string` wiki.

## Alternatives

These are some alternatives to `browserify-string`:

### [`jstransformer-browserify`](http://npm.im/jstransformer-browserify)

``` js
var browserify = require('jstransformer')(require('jstransformer-browserify'))
browserify.renderAsync('var a = "Hello World";', function (err, data) {
  data.body
  //=> Compiled JavaScript
});
```