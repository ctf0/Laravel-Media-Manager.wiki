the new mix requires some extra setup to make things work especially that we are now using wp v5, so

- check [mix UPGRADE.md](https://github.com/JeffreyWay/laravel-mix/blob/master/UPGRADE.md)

- under `webpack.mix.js`, add `vue()` to your js files ex.

```js
mix.js('resources/assets/js/app.js', 'public/js').vue()
```

- under `app.js`

```js
// instead of
window.Vue = require('vue')

// use 
import Vue from 'vue'
```