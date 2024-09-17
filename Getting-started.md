## Getting started

### What is Vue Form Generator?
Vue Form Generator (or `vue3-form-generator`) is a Vue3 schema-based form generator component, based on the Vue 2 library [`vue-form-generator`](https://github.com/vue-generators/vue-form-generator/). It generates the html and components based on the schema provided, when a value changes, that change will immediately be reflected inside the model of that schema.
<br><br>
A minimal example would look something like this:
```vue
<template>
   <vue-form-generator :schema="form.schema" :model="form.model"/>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
  model: {
    name: '',
    terms: false,
  },
  schema: {
    fields: [
      {
        name: 'name',
        label: 'Name',
        type: 'input',
        inputType: 'text',
        model: 'name',
        placeholder: "Write name...",
        readonly: false,
        required: true,
      },
      {
        name: 'terms',
        label: 'Accept terms and conditions',
        type: 'input',
        inputType: 'checkbox',
        model: 'terms',
      }
    ]
  }
})
</script>
```

### Installing the plugin
Install the plugin like this in your `main.js` file.
```js
// ...

import VueFormGenerator from 'vue3-form-generator'

app.use(VueFormGenerator)

// ...
```