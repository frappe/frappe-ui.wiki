Since its a single file component, there's no separate `Tablist` , `TabPanel` components.

1) provides two slots instead: 
1) `tab-item`
2) `tab-panel`

each provides the `tab` binding.

Example code to configure tabpanel : 

## Before 

```html
  <Tabs>
        <TabList />
        <TabPanel v-slot="{ tab }" class="h-full">
            {{ tab.content }}
        </TabPanel>
 </Tabs>
```

## After

use the `tab-panel` slot
```html
      <Tabs>
        <template #tab-panel="{ tab }">
            {{ tab.content }}
        </template>
      </Tabs>
```

