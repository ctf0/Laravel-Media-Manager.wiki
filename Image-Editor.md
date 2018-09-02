[![](https://user-images.githubusercontent.com/7388088/36302642-dac4f2be-1311-11e8-96dd-7fed1ef199ec.jpg)](https://user-images.githubusercontent.com/7388088/36302642-dac4f2be-1311-11e8-96dd-7fed1ef199ec.jpg)

> Starting from **v2.5.0**, we now have a full image editor that can **"crop, zoom, flip, rotate"**, pretty much everything [cropperjs](https://fengyuanchen.github.io/photo-editor/) offers + almost all of the filters [camanjs](https://github.com/meltingice/CamanJS) have.

## Optimize Edited Images On Save

if you use any of the image optimizers that runs on the uploaded files you will surely miss that option as it's not possible to have the same over the editor result but gladly there is a way around that.

for example using [spatie/laravel-image-optimizer](https://github.com/spatie/laravel-image-optimizer) we can run the optimization on the fly through an event like so

```php
// doesnt work with cloud disk 
// https://github.com/spatie/laravel-image-optimizer/issues/40#issuecomment-356862905

Event::listen('MMFileSaved', function ($file_path) {
    app(\Spatie\ImageOptimizer\OptimizerChain::class)->optimize($file_path);
});
```

so every time you save an image 
- it gets saved to disk
- then it gets optimized 💥 💪

## Notes

- we don't apply the changes directly to the original image, instead you will get a new file with the same name + a random one to keep it unique.

- gif editing is not supported https://github.com/fengyuanchen/cropperjs/issues/45 😢

- i don't know how to apply the filters as in the [camanjs example](http://camanjs.com/examples/)[repo](https://github.com/meltingice/CamanJS-Site), so any help is appreciated.

- lastly, if anyone knows a better alternative for CamanJs which seems abandoned, PRs are welcome or open a ticket with an implementation demo and i will add it. 

- for cropper or caman to work with cloud based images, u need to configure `cross-origin` headers [docs](https://github.com/fengyuanchen/cropperjs#notes) / [issue](https://github.com/fengyuanchen/cropperjs/issues/258)

## Extra

- https://github.com/fengyuanchen/cropperjs/issues/19
- https://developers.google.com/web/fundamentals/performance/optimizing-content-efficiency/replace-animated-gifs-with-video/