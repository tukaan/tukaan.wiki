# The main window

If you want to create a Tukaan app, you first need to instantiate the `tukaan.App` object. This will be the main window of the application and you can only create one instance of it. This object will implicitly initialize the embedded Tcl/Tk interpreter, with which the GUI is created. If this window is closed, the interpreter will stop and the whole GUI will be destroyed.

The `run` method of the main window will start the main event loop, which will listen for events in the GUI (like mouse-clicks, key-presses). 
<details>
<summary>Open this &lt;details&gt; element to see how this main event loop works (in pseudocode)</summary>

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

...

app.run()
```
Or alternatively, thanks to context managers, you can use the with statement, which will ensure, that the `run` method is called, when the program exists from it.
```python
import tukaan

with tukaan.App() as app:
    ...
```

# Things you can do with a window in Tukaan

## Methods

### Restore
Restores the window (makes it to be normal status), regardless of what state it was in.

```python
window.restore()
```

<details>
<summary>Types</summary>

```python
def restore(self) -> None: ...
```

</details>

### Maximize
Maximizes the window.

```python
window.maximize()
```

<details>
<summary>Types</summary>

```python
def maximize(self) -> None: ...
```

</details>

### Minimize
Minimizes the window.

```python
window.minimize()
```

<details>
<summary>Types</summary>

```python
def minimize(self) -> None: ...
```

</details>


### Fullscreen
Makes the window fill the whole screen. Nothing is visible except the content of the window.

```python
window.fullscreen()
```

<details>
<summary>Types</summary>

```python
def fullscreen(self) -> None: ...
```

</details>


### Focus
Forces the window to come into focus. On most platforms, this just causes the application icon to blink in the panel/taskbar.

```python
window.focus()
```

<details>
<summary>Types</summary>

```python
def focus(self) -> None: ...
```

</details>

### Group
Groups the window with another window.

```python
window.group(other_window)
```

<details>
<summary>Types</summary>

```python
def group(self, other: WindowManager) -> None: ...
```

</details>

## Properties, and getter-setter methods

You can query all window attributes with the `window.get_<attribute_name>` method, or with the `window.<attribute_name>` property

### Title
By default, the title of the window will be "Tukaan window". You can change or query it with the `title` property, or with the `get_title` and `set_title` methods. You can also set this when creating the window.

```python
tukaan.App(title="Window title")  # Create the window with the given title
```
```python
window.title = "Window title"  # Set the title
```
```python
current_title = window.title  # Query the title
```

<details>
<summary>Types</summary>

```python
def get_title(self) -> str: ...
def set_title(self, new_title: str = ...) -> None: ...
```

</details>


### Size
By default, the size of the window is 200 by 200 pixels. You can change or query it with the `size` property, or with the `get_size` and`set_size` methods. You can change or query both the width and height with the `width` or `height` property, or with the `get_{width|height}` and `set_{width|height}` methods. You can also set the width and height when creating the window. 

```python
tukaan.App(width=400, height=100)  # Create the window with the given width and height
```
```python
window.size = (305, 173)  # Set size
```
```python
size = window.size  # Returns a 'Size' namedtuple with 'width' and 'height' fields
```

<details>
<summary>Types</summary>

```python
def get_width(self) -> int: ...
def set_width(self, new_width: int) -> None: ...
def get_height(self) -> int: ...
def set_height(self, new_height: int) -> None: ...
def get_size(self) -> Size: ...
def set_size(self, new_size: Union[Size, tuple[int, int], int]) -> None: ...
```

</details>

### Position
You can change or query the window's position with the `position` property, or with the `get_position` and`set_position` methods. You can change or query both the x and y position with the `x` or `y` property, or with the `get_{x|y}` and `set_{x|y}` methods.

```python
window.position = (1046, 260)  # Set x and y
window.position = "center"  # WARNING: Currently doesn't work with dual-monitors
```
```python
position = window.position  # Returns a 'Position' namedtuple with 'x' and 'y' fields
```

<details>
<summary>Types</summary>

```python
def get_x(self) -> int: ...
def set_x(self, new_x: int) -> None: ...
def get_y(self) -> int: ...
def set_y(self, new_y: int) -> None: ...
def get_position(self) -> Position: ...
def set_position(self, new_position: Union[Position, tuple[int, int], int, Literal["center", "top-left", "top-right", "bottom-left", "bottom-right"]]) -> None: ...
```

</details>

### On close callback
```python
def func():
    if CAN_BE_CLOSED:
        print("Closing window")
        window.destroy()

window.on_close_callback = func

window.on_close_callback.__call__()  # You can query this callback, and run it explicitly if you want
```
or by decorating a function with `window.on_close` like this:
```python
@window.on_close
def close(app):
    if CAN_BE_CLOSED:
        print("Closing window")
        return True
    else:
        print("Can't close")
        return False
```
where the function returns **True** if the window should be closed, and **False** if not. The window instance to be closed will be passed as a single argument, sou you can access it in the function.

<details>
<summary>Types</summary>

```python
def on_close(self, func: Callable[[WindowManager], bool]) -> Callable[[], None]: ...
def get_on_close_callback(self) -> Callable[[WindowManager], bool]: ...
def set_on_close_callback(self, callback: Callable[[WindowManager], bool]) -> None: ...
```

</details>
