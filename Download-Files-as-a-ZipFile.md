> ## Update<br>
> from `v3.1.0` zip download will have persisted folder hierarchy 

currently we have only one way to download files, but when you try to download a multiple items, your machine/device downloads folder quickly becomes a mess.

so to solve that, we now have 2 options for downloading files

- 1- you can download separate files like normal.
- 2- download selected files as a **.zip** file.

## Notes

- to track the **zip progress/errors**, we used to use **SSE** but it wasnt quick enough nor accurate enough, so we switched to websockets through [laravel-echo](https://laravel.com/docs/6.x/broadcasting#installing-laravel-echo) still if you decided not to use it you wont be able to track the zip stream operations.