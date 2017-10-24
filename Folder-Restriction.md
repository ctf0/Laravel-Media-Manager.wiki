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
@include('MediaManager::_partial', ['path'=>'users/admin/pdfs'])
```

Now the manager will open the folder `pdfs` & display its content like normal while ignoring other folders.

> note that user can't navigate to any directory and will only be restricted to that folder content.