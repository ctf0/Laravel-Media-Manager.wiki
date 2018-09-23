let's say you have this structure

```
root "/"
  |_users
    |_admin
      |_pdfs
    |_testing
  |_clients
  |_others
```

and you want to hide both `others` & `users/testing`, so the param would be

```blade
@include('MediaManager::_manager', ['hidePath'=>['others', 'users/testing']])
```

- the passed param have to be an `array` of items <u>not</u> a string

> ## Ps:
make sure to refresh the cache when u switch this mode on or off