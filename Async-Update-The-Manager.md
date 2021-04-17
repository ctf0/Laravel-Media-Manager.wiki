to make the manager as much reliable as possible, we need a way to update the manager files list when any operation is made "upload, delete, rename, etc..".

so up until now every user was on his own, until the cache is cleared or he tries to do something on an item that isnt really there & get hit with an error.

so to fix all of that we now use `websockets` through [laravel-echo](https://laravel.com/docs/5.5/broadcasting#installing-laravel-echo), which is optional but if you want to get the best experience possible, then make sure to follow the docs and install it.

> the operations covered are
- new folder
- upload
- image edit
- rename
- delete
- move/copy
- lock/unlock
- change visibility 


## Notes

- [enable_broadcasting](https://github.com/ctf0/Laravel-Media-Manager/blob/master/src/config/mediaManager.php#L102) must be on.

- the manager broadcast use [->toOthers()](https://laravel.com/docs/5.6/broadcasting#only-to-others) to make sure the user don't get a double modification when he make any operation,  
so in-order for that to work make sure that you [register `echo` after `axios`](https://github.com/ctf0/Laravel-Media-Manager/blob/eec2df66983f73c4909dce331466d06c28d8e732/src/resources/assets/js/manager.js#L39-L44), otherwise the laravel [defaults](https://github.com/laravel/echo/blob/8fc1968ef9a4f2fab5bb7110c963e5fc75f84ede/src/echo.ts#L69-L77) wont work.