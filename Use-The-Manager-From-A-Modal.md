starting from v2 you will be able to use the manager from within a modal, this enables much more flexibility & transform the package into a true media manager for all of your website content. 

and here's a small example on how easy to get it to work.

- create a vue component to wrap around the manager
```vue
<script>
export default {
    name: 'example-comp',
    data() {
        return {
            showModal: false,
            selectedFile: ''
        }
    },
    mounted() {
        EventHub.listen('file_selected', (path) => {
            this.selectedFile = path
        })
    },
    methods: {
        toggleModal(selector = null) {
            if (!selector) {
                $('#media').removeClass('is-active')
                this.showModal = false

                return EventHub.fire('modal-hide')
            }

            this.showModal = true

            setTimeout(() => {
                $(selector).addClass('is-active')
                EventHub.fire('modal-show')
            }, 100)
        },
    },
    render () {}
}
</script>
```

- register the component
```js
Vue.component('ExampleComp', require('./path/to/ExampleComp.vue'))
```

- the blade view

```blade
<example-comp inline-template>
    {{-- preview --}}
    <img :src="selectedFile">

    {{-- toggle modal --}}
    <button class="button" @click="toggleModal('#media')">toggle modal</button>

    {{-- manager --}}
    <div class="field" v-if="showModal">
        <div class="modal animated fadeIn" id="media">
            <div class="modal-background" @click="toggleModal()"></div>
            <div class="modal-content animated fadeInDown">
                <div class="box">
                    @include('MediaManager::_partial')
                </div>
            </div>
            <button class="modal-close is-large" @click="toggleModal()"></button>
        </div>
    </div>
</example-comp>
```

> now we have a couple of info you need to know about
>  + 1st: each time you select a file inside the manager, an event will fire with the full path of that file, so now we can catch it inside our component and display a preview like above.
>
>  + 2nd: we need to use `v-if="showModal"` to prevent the manager shortcuts leaking into the parent view of the modal, otherwise using any of the shortcuts will trigger its event inside the modal even if it's not visible.
>
>  + 3rd: we use `setTimeout` when toggling the manager on to avoid console errors for the animation event, it won't make any difference in the ux but i prefer to keep the console clean.


## Because we are now using the manager as a partial instead of full page, it means you can restrict any of the manager options through passing an array of options, ex.
```blade
@include('MediaManager::_partial', ['no_bulk'=>true])

// and inside the partial use it like
@if (!isset($no_bulk))
    ...
@endif
```

and now if the `$no_bulk` is available that condition will fire & if not no changes will be made. 