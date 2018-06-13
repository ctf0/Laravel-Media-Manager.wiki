> ## Update<br>
> from `v3.0.5` zip download will have persisted folder hierarchy 

currently we have only one way to download files, but when you try to download a multiple items, your machine/device downloads folder quickly becomes a mess.

so to solve that, we now have 2 options for downloading files

- 1- you can download separate files like normal.
- 2- download selected files as a **.zip** file.

## Notes

- to track the **zip progress/errors**, we use websockets through [laravel-echo](https://laravel.com/docs/5.5/broadcasting#installing-laravel-echo), however if you dont want to use it its okay but you wont be able to track the zip stream operations.