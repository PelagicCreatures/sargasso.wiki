### Serving modules from your project

#### ES Module

docs for using parcel and pre bundled sargasso modules coming soon

#### IIFE Bundling

```
npm install @pelagiccreatures/sargasso --save-dev
```

You can use the .iife.js bundles in the /dist directory of the \@PelagicCreatures modules by copying them to a public directory on your server and referencing them in script tags in your html.
```
node_modules/@PelagicCreatures/Sargasso/dist/sargasso.iife.js
```

-or-

You can also bundle sargasso modules with your own es6 code using rollup.

```
npm install npx -g
npm install rollup --save-dev
npm install @rollup/plugin-json --save-dev
npm install @rollup/plugin-commonjs --save-dev
npm install @rollup/plugin-node-resolve --save-dev
npm install rollup-plugin-terser --save-dev
```

app.js root browser javascript app for bundle
```javascript
import { Sargasso, utils, loadPageHandler } from '@pelagiccreatures/sargasso'

const boot = () => {
  utils.bootSargasso({})
}

class MyClass extends Sargasso {
  start() {
    this.queueFrame(() => {
      this.element.innerHTML += ' <strong>Started!</strong>'
    })
    super.start()
  }
}

// Register MyClass to the Sargasso framework
utils.registerSargassoClass('MyClass',MyClass)

export {
  boot
}
```

html
```html
<!DOCTYPE html>
  <body>
    <div data-sargasso-class="MyClass">Hello World</div>

    <script src="public/dist/js/userapp.iife.js" defer></script>
    <script defer>
      window.onload= () => {
        App.boot()
      }
    </script>
  </body>
</html>
```

#### Create a rollup config file
Set input and output ass needed.

rollup.config.js
```javascript
import commonjs from '@rollup/plugin-commonjs'
import nodeResolve from '@rollup/plugin-node-resolve'
import json from '@rollup/plugin-json'

import {
  terser
}
  from 'rollup-plugin-terser'

export default {
  input: './app.js', // <<< location of your es6 code

  output: {
    format: 'iife',
    file: 'public/dist/js/userapp.iife.js', // <<< where to save the browser bundle
    name: 'App', // <<< global variable where app.js exports are exposed
    sourcemap: true,
    compact: true
  },

  plugins: [
    json(),
    commonjs({}),
    nodeResolve({
      preferBuiltins: false,
      dedupe: (dep) => {
        return dep.match(/^(@pelagiccreatures|lodash|js-cookie)/)
      }
    }),
    terser({
      output: {
        comments: false
      },
      keep_classnames: true,
      keep_fnames: true
    })
  ]
}
```

Make the bundle
```
npx rollup --no-treeshake --no-freeze -c rollup.config.js
```
