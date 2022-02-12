# The main window

If you want to create a Tukaan app, you first need to instantiate the `tukaan.App` object. This will be the main window of the application and you can only create one instance of it. This object will implicitly initialize the embedded Tcl/Tk interpreter, with which the GUI is created. If this window is closed, the interpreter will stop and the whole GUI will be destroyed.

The `run` method of the main window will start the main event loop, which will listen for events in the GUI (like mouse-clicks, key-presses). 
<details>
<summary>open this &lt;details&gt; element to see how this main event loop works (in pseudocode)</summary>

```python
while main_window_is_open():
    wait_for_an_event()
    event = event_queue.pop()
    event.handle()
```

</details>

If you don't use this run method, the window will only appear for a moment and then close.\
This function will block until the main window is closed.
```python
import tukaan

app = tukaan.App()

app.run()
```
Or alternatively, thank to context managers, you can use the with statement, which will ensure, that the `run` method is called, when the program exists from it.
```python
import tukaan

with tukaan.App() as app:
    ...
```