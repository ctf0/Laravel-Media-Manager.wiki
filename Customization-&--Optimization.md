# Customization

> to change the sidebar location from "right > left" or vise versa

add `__stack-files-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L53)

<br>

> to change the breadcrumb bar location from "top > bottom" or vise versa

add `__stack-reverse` class to the manager [wrapping div](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L53) 

<br>

> to remove scroll bars on windows

add `hide-native-scrollbar` class to the manager [component div](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php#L3)

<br>
<br>

# Optimization

> if you don't care about the animation for **( loading files / ajax call failed / no files found / no search items found )**

- also if [`save-data mode`](https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/save-data/) is on we wont load it which saves you about [200kb or something](https://bundlephobia.com/result?p=lottie-web@5.3.1)

you can simply comment out this [line](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/assets/js/manager.js#L61)

<br>

> to keep the package as small as possible, the upload panel bg "patterns" folder now have only one image

other images are moved to [patterns branch](https://github.com/ctf0/Laravel-Media-Manager/tree/patterns).

you can also download & add as many more as you want to your setup inside _**"resources/assets/vendor/MediaManager/dist/patterns"**_ and the manager will pick them up.

<br>

> when changing the storage disk

make sure to clear both `local storage & IndexedDb` in the browser storage to avoid errors of previously visited folders which won't be available. **"long pressing the manager refresh button does that for you"**

<br>

> when using the manager with a cloud storage

first we dont use the laravel default methods to collect the data and here is [why](https://github.com/ctf0/Laravel-Media-Manager/issues/28) instead the manager does its best to minimize the request time as much as possible,  
however sometimes the request could take long which might lead to a timeout because of `nginx/apache` execution time **"defaults to 30 seconds max"**, so to avoid that make sure to change the timeout value to something like `300` or more if your connection is slow.

<br>

> text selection

[hammerjs disable it by default](https://hammerjs.github.io/tips/) but if you still need it, then [find the part](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/resources/views/_manager.blade.php) you need to change with `<v-touch>` tag & update it to
```html
<v-touch :options="{cssProps: {userSelectString: true }} 
```

<br>

> hammerjs event bubbling

the event propagation in hammerjs is a f*cken mess, so to get around the interference of the manager gestures and the outside world
- first create a helper method
  - btw you can instead turn the below into a [global mixin](https://vuejs.org/v2/guide/mixins.html#Global-Mixin)
```js
data() {
    return {
        stopHammerPropagateFired: false
    }
},
methods: {
    checkForHammerEvent() {
        return new Promise((resolve, reject) => {
            // check for event
            EventHub.listen('stopHammerPropagate', () => {
                this.stopHammerPropagateFired = true
                return resolve()
            })

            // fall back
            setTimeout(() => {
                if (!this.stopHammerPropagateFired) {
                    return reject()
                }
            }, 50)
        })
    }
}
```
- next inside the method you've bound to `hammerjs` or `vue-touch` add
```js
return this.checkForHammerEvent().catch(() => {
   // do your thing
})
```

<br>

> uploading large files gives error

dropzone by default allow files up to `256MB` but also php have restrictions for uploaded file size which is `128MB` so make sure to change it [google](https://www.google.com.eg/search?q=php+upload+limit&oq=php+upload+limit&aqs=chrome..69i57j0l5.3815j0j4&sourceid=chrome&ie=UTF-8)