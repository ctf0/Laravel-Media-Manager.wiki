the new mix requires some extra setup to make things work especially that we are now using wp v5, so

- check [mix UPGRADE.md](https://github.com/JeffreyWay/laravel-mix/blob/master/UPGRADE.md)

- under `webpack.mix.js`

```js
mix.js('resources/assets/js/app.js', 'public/js').vue()

mix.webpackConfig({
    resolve: { // until mix issue is solved
        alias: {
            // get arround errors like 
            // 'window.Vue.use is not a function' or 'Vue is not a constructor'
            vue: 'vue/dist/vue.js'
        }
    },
    plugins: [
        // fix ReferenceError: Buffer/process is not defined
        new webpack.ProvidePlugin({
            process : 'process/browser',
            Buffer  : ['buffer', 'Buffer']
        })
    ]
})
```
