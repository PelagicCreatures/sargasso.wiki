### Usage Overview (Using CDN es modules)

This simple example loads the framework and defines a simple Sargasso element controller that says "Hello World!".

example/example1.html
```html
<!DOCTYPE html>
<html>
<head>
  <title>Example Sargasso Element</title>
</head>
<body>
  <h3>First Sargasso Element</h3>

  <!-- sargasso custom element tag is the class name in KebabCase -->
  <sargasso-hello-world></sargasso-hello-world>

  <!-- use javascript modules in browser -->
  <script async src="https://unpkg.com/es-module-shims@0.13.1/dist/es-module-shims.js"></script>
  <script type="importmap">
  {
    "imports": {
      "@pelagiccreatures/sargasso": "https://unpkg.com/@pelagiccreatures/sargasso/dist/sargasso.mjs"
    }
  }
  </script>
  <script type="module">
    import { Sargasso, utils } from "@pelagiccreatures/sargasso"

    // define HelloWorld as a subclass of Sargasso, classname in CamelCase
    class HelloWorld extends Sargasso {
      start() {
        // use an animation frame
        this.queueFrame(() => {
          this.element.innerHTML = 'Hello World!'
        })
        super.start()
      }
    }

    // Register HelloWorld class as a custom element
    utils.registerSargassoClass('HelloWorld', HelloWorld)

    // Start Sargasso
    utils.bootSargasso()
  </script>
</body>
</html>
```
[Try It](https://stackblitz.com/edit/sargasso-example-1)

Sargasso custom element controllers are javascript Objects that are subclasses of the framework's Sargasso class. Custom behavior is defined by overriding public methods of the base class.

#### Custom Element tags to specify classname

All major current browsers support custom elements ([current compatibility](https://caniuse.com/#feat=custom-elementsv1) The class name is the kebab-case of your subclass name so MyClass becomes sargasso-my-class:

```html
<sargasso-my-class>This works in <em>all reasonably modern</em> browsers</sargasso-my-class>
```

Multiple sargasso classes can be supplied as unary attributes on the custom element tag.

```html
<sargasso-my-class sargasso-my-other-class>This works in <em>all reasonably modern</em> browsers</sargasso-my-class>
```

#### Using data-sargasso-class to specify Sargasso classname
Alternately, Sargasso watches the DOM for any elements tagged with the `data-sargasso-class` attribute which can be one classname or a list of classnames.

```html
<body data-sargasso-class="MyClass, MyOtherClass">This works in all browsers</body>
```

You can also defer the instantiation using the lazy method by tagging it with `data-lazy-sargasso-class` instead of `data-sargasso-class` which will only start up the controller when the element becomes visible in the viewport.
