### Overview
We used to import all our components from the root index file. There was no way for bundlers (vite) to tree shake unused code. This led to larger bundle sizes and performance issues. [PR](https://github.com/frappe/frappe-ui/pull/445)

### Available imports / sub-paths
- `frappe-ui` - Most commonly used components, composables, types & utilities.
- `frappe-ui/frappe` - All components, composables & utilities related to Frappe Apps.
- `frappe-ui/icons` - All icons exported from Frappe UI, can be found here.

### frappe-ui configuration imports

- `frappe-ui/tailwind` - Tailwind preset for Frappe UI. Import it in your tailwind.config.js
- `frappe-ui/vite` - Vite configuration for Frappe UI. Import it in your vite.config file
- `frappe-ui/style.css` - Global styles for Frappe UI. Import it in your main CSS file
- `frappe-ui/tsconfig.base.json` - Base tsconfig for Frappe UI. Extend it in your tsconfig.json. This file configures how the TS compiler will behave. Provides this via "compilerOptions". Can be extended in your project's tsconfig.json. To override specific options, you can specify them in your tsconfig.json file of your app.


### Migration steps
1. Change imports like
> `import Badge from "frappe-ui/src/components/Badge/Badge.vue"`
>  to
> `import { Badge } from "frappe-ui"`
Most of the nested imports will be covered like this. If by chance some file / function is missed, please raise an issue or add that file into root `index.ts` file.

2. Import all icons from `frappe-ui/icons`

3. In tailwind.config.js, change 
> `import frappeUIPreset from "frappe-ui/src/tailwind/preset";`
> to
> `import frappeUIPreset from "frappe-ui/tailwind";`

4. In your index.css or main css file, change
> `@import "frappe-ui/src/style.css";`
> to
> `@import "frappe-ui/style.css";`

5. For ts projects, frappe-ui now provides a base tsconfig. To use it, extend it in your tsconfig.json like this
```json
{
  "extends": "frappe-ui/tsconfig.base.json",
  "compilerOptions": {
	// your overrides here
  }
}
```


### Results
All apps using frappe-ui should see a significant reduction in bundle size almost 2.5x times.


**Local site testing:**

App name | Before | After | Times
-- | -- | -- | --
Helpdesk | 2540 KBs | 816KBs | ~3x
CRM | ~2450 KBs | ~620KBs | ~4x
Drive | ~3000 KBs | ~1200 KBs | ~3x

**Production site testing:**

**Before**
<img width="2936" height="146" alt="image" src="https://github.com/user-attachments/assets/dfc831a6-bec1-4c6d-b79e-133d0b38041a" />


**After**
<img width="2936" height="146" alt="image" src="https://github.com/user-attachments/assets/f6906f2f-f775-4599-9b07-12ee9d3f042d" />


793 KBs to 227 KBs
 ~2.5x reduction in bundle size
