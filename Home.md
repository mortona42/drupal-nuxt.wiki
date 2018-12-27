Welcome to the drupal-nuxt wiki!

***
How do you use site config data?

You don't. Fake it by creating a custom block type and adding the fields you want for global config.

Create a block with this type, and copy it's uuid into nuxt.config.js, in const siteUuid.

The Site component is built to pull fields off this site block.

***

How do you print a text field?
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

What is JSON API?
It's a standard definition for API design. By building the front and back end according to this spec, we can achieve interoperability of data. The JSON API module for Drupal exposes all content entities as resources in the API, and links are provided to related entities such as the node author, or paragraphs. This repo demos a Nuxt app that consumes from Drupal's JSON API endpoints to create a high performance web app.

***

How do you work with links?

How do you work with paths?

How do you work with paragraphs?


