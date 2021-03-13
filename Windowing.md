Quo can provide a window and OpenGL context on both Windows and X11-based Linux desktop environments.

## quo_Window
| Property       | Type                | Description                                                                                       |
|----------------|---------------------|---------------------------------------------------------------------------------------------------|
| device_context | quo_GLDeviceContext | Platform OpenGL device context                                                                    |
| render_context | quo_GLRenderContext | Platform OpenGL render context                                                                    |
| is_open        | quo_bool            | Stores whether the window is currently open or not. Set to false when the close button is pressed |
| is_focused     | quo_bool            | Stores whether the window has focus                                                               |
| width          | int                 | Width of the window.                                                                              |
| height         | int                 | Height of the window.                                                                             |
| frame_time     | double              | Time it took to complete the last frame                                                           |
| now_time       | double              | For internal use, to calculate frame_time                                                         |
| old_time       | double              | For internal use, to calculate frame_time                                                         |
| fps            | double              | Frames per second                                                                                 |
| key_map        | quo_InputHashTable  | For internal use, platform keymapping                                                             |

## Functions

#### `void quo_init_window(quo_Window* window, int w, int h, quo_bool resizable)`
Open a new platform window. Takes a pointer to the window to create.

#### `void quo_set_window_title(quo_Window* window, const char* title)`
Set the title/caption of a window.

#### `void quo_update_window(quo_Window* window)`
Called at the end of a frame to swap the window buffers and flush out events

#### `void quo_update_window_events(quo_Window* window)`
Called at the beginning of a frame to poll for new events

#### `void quo_free_window(quo_Window* window)`
Destroy a window