same as [Hide Files With Extension](https://github.com/ctf0/Laravel-Media-Manager/wiki/Hide-Files-With-Extension)

so for example let's say you have this structure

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
@include('MediaManager::_manager', ['hidePaths'=>['others', 'users/testing']])
```

\\\ **Note** that the passed param have to be an `array` of items <u>not</u> a string