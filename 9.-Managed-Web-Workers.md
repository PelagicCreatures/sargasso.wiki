You should offload compute heavy tasks to a new thread when possible.

| method | description |
| ------ | ----------- |
| workerStart(id, codeOrURL) | start a web worker with id. Ignored if worker id already installed. |
| workerPostMessage(id, data {}) | send the worker tagged with `id` a message. the message must be an object which can have any structure you want to pass to the worker |

Sargasso controllers have built in managed Web Workers that can be defined in external scripts or inline code blobs simplifying the management of running workers.

The worker code runs when it receives an onmessage event.

A web worker, once installed, could be used by many instances so sargasso sets e.data.uid to the id on the instance that is invoking the worker which we need to pass back in the postMessage so we know who is who.

example/example4.html
```html
<!DOCTYPE html>
<html>
<head>
  <title>Example Sargasso Element</title>
</head>
<body>
  <h3>First Sargasso Element</h3>

  <sargasso-my-class data-name="custom" data-count-to="10">Will count to 10</sargasso-my-class>

  <div data-sargasso-class="MyClass" data-name="div" data-count-to="20">Will count to 20</div>

  <script src="https://cdn.jsdelivr.net/npm/@pelagiccreatures/sargasso/dist/sargasso.iife.js"></script>
  <script defer>
    window.onload = () => {

      // define MyClass as a subclass of Sargasso
      class MyClass extends SargassoModule.Sargasso {
        start() {
          super.start()

          // this worker increments a counter every second and posts a message back us
          const task = `let counters= {}
            onmessage = async (e) => {
              if(!counters[e.data.uid]) { counters[e.data.uid] = e.data.count }
              setInterval(()=>{
                self.postMessage({ uid: e.data.uid, me:e.data.me, count: ++counters[e.data.uid] })
              },1000)
            }`

          // register the worker
          this.workerStart('mytask', task)

          // start the worker working
          this.workerPostMessage('mytask', {
            me: this.element.getAttribute('data-name'),
            count: 0
          })
        }

        workerOnMessage (id, data) {
          if(id === 'mytask') { // only neeed to test this is running multiple workers
            if(data.count == this.element.getAttribute('data-count-to')) {
              this.stopWorker('mytask')
            }
            this.queueFrame(()=>{
              this.element.innerHTML = data.me + ' says ' + data.count
            })
          }
        }
      }

      // Register MyClass to the Sargasso framework
      SargassoModule.utils.registerSargassoClass('MyClass', MyClass)

      // Start Sargasso
      SargassoModule.utils.bootSargasso()
    }
  </script>
</body>
</html>

```
[Try It](https://stackblitz.com/edit/sargasso-example-4)

