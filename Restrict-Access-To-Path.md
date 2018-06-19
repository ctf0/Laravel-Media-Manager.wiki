let's say you have this structure

```
root "/"
  |_users
    |_admin
      |_pdfs
        |_billings
    |_testing
  |_clients
  |_others
```

and you want to allow access to only `pdfs`, so the params would be

```blade
@include('MediaManager::_manager', ['restrict' => [
    'path' => 'users/admin/pdfs', 
    'uploadTypes' => ['image/*', 'application/pdf'], // mime-types
    'uploadsize' => 5 // in MB
]])
```

- all the params are optional, so you can use only what u need.
- the `uploadTypes` param have to be an `array` of items <u>not</u> a string.

<br>

## User Example
> - in user model
> ```php
> // ...
>
> class User extends Authenticatable
> {
>     // ...
>
>     public static function boot()
>     {
>         parent::boot();
>
>         $disk = app('filesystem')->disk(config('mediaManager.storage_disk'));
>
>         static::created(function ($model) use ($disk) {
>             $disk->makeDirectory('users/' . $model->id);
>         });
>
>         static::deleted(function ($model) use ($disk) {
>             $disk->deleteDirectory('users/' . $model->id);
>         });
>     }
> }
> ```
>
> - in user profile edit page [Use The Manager From A Modal](https://github.com/ctf0/Laravel-Media-Manager/wiki/Use-The-Manager-From-A-Modal)
> ```blade
> <div v-if="inputName">
>     @include('MediaManager::extras._modal', ['restrict' => [
>         'path'        => "users/$user->id", 
>         'uploadTypes' => ['image/*'], 
>         'uploadsize'  => 2
>     ]])
> </div>
> ```

<br>

## Notes

#### when the `path param` is used
> - disable
>     + new-folder btn
>     + move/copy btn
>     + breadcrumb/path bar
>     + folders
>     + navigation
>     + global search

#### when `uploadTypes or uploadsize` is used
> - disable
>     + upload from url

<br>

> ## Ps:
make sure to refresh the cache when u switch this mode on or off