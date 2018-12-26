Welcome to the drupal-nuxt wiki!

***

How do you print field text?
Given drupal field text:
```
{body: 
   { value: '<p>This is my dummy site.</p>\r\n',
     format: 'basic_html',
     processed: '<p>This is my dummy site.</p>',
     summary: '' }}
```
Use:
```html
<div v-html="site.body.value" />
```

***

What is the : syntax in the html below?
``` html
<template>
  <div>
    <div class="columns" v-for="(column, rowIndex) in columns" :key="rowIndex">
      <div v-for="(item, index) in column" :key="index" :class="columnClasses">
        <slot :item="item"></slot>
      </div>
    </div>
  </div>
</template>
```
href="/jsonapi/node/page/{{ page.id }}": Interpolation inside attributes has been removed. Use v-bind or the colon shorthand instead. For example, instead of `<div id="{{ val }}">`, use `<div :id="val">`.

***

How do you work with links?

How do you work with paths?

How do you work with paragraphs?


