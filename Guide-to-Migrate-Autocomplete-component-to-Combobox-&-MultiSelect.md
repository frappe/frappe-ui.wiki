### Autocomplete Deprecation

The Autocomplete component is deprecated and will be removed in the next major release.

- It has been split into two components: Combobox and MultiSelect

Combobox 

```html
<Combobox
  :options="options"
  v-model="val"
  placeholder="Select option"
/> 
 
<MultiSelect
  :options="options"
  v-model="val"
  placeholder="Select option"
/>
```

Check their story files for extensive examples: [Combobox](https://github.com/frappe/frappe-ui/blob/main/src/components/Combobox/Combobox.story.vue
) [MultiSelect](https://github.com/frappe/frappe-ui/blob/main/src/components/MultiSelect/MultiSelect.story.vue
)




