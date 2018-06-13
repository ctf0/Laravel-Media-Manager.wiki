to make the manager as much reliable as possible, we need a way to update the manager files list when even an operation is made "upload, delete, rename, etc..".

so up until now every user was on his own, until the cache is cleared or try to do any operation on an item that isnt really there just to get hit with an error.

so to fix all that we now use the websockets through [laravel-echo](https://laravel.com/docs/5.5/broadcasting#installing-laravel-echo), which is optional but if you want to get the best experiance possible, then make sure to follow the docs and install it.

## Notes

- the manager broadcast [->toOthers()](https://laravel.com/docs/5.6/broadcasting#only-to-others)`->toOthers()` to make sure the user dont get a double modification of files on the client side,
so in-order for that to work make sure that you register echo after you register axios, otherwise the laravel [defaults}(https://github.com/laravel/echo/blob/8fc1968ef9a4f2fab5bb7110c963e5fc75f84ede/src/echo.ts#L69-L76) wont work.