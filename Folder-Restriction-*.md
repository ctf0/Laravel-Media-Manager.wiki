> ## Update<br>
> after latest updates, restricting to nested path is no longer possible, so for now you should restrict to first level only ex.
> ```blade
> @include('MediaManager::_manager', ['path'=>'users'])
> ```
> you can still use nested path like b4 but operations like `open folder, move, upload` will give errors,
> so its better to be avoided for now.

<br>

so let's say you have different groups of users on your website & you want to enable the manager to each group while restricting the access to the folders, ex..

```
root "/"
  |_users
    |_admin
      |_pdfs
  |_clients
  |_others
```

## Well Now It's Possible 💪 👯 🔥 

when you include the manager partial, set a variable `path` equal to the path you want to access directly, ex..

```blade
@include('MediaManager::_manager', ['path'=>'users/admin/pdfs'])
```

Now the manager will automatically start at the folder `pdfs`, also the user won't be able to navigate up to any other directory and will only be restricted to that folder content.