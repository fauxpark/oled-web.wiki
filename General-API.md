Here you will find documentation for the general display endpoints, located under `/api`.

## `GET /api/state`

Returns the current state of the display. This includes properties such as the width and height, whether the display is currently scrolling, the contrast level, etc.

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": {
        "width": 128,
        "height": 64,
        "initialised": false,
        "displayOn": false,
        "inverted": false,
        "hFlipped": false,
        "vFlipped": false,
        "scrolling": false,
        "contrast": 0,
        "offset": 0
    }
}
```

## `POST /api/startup`

Begins the startup procedure for the display and returns the new display state.

## `POST /api/shutdown`

Begins the shutdown procedure for the display and returns the new display state.

## `POST /api/on`

Turns the display on and returns the new value of `displayOn`. Note that this is not the same as starting up the display.

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": true
}
```

## `POST /api/off`

Turns the display off and returns the new value of `displayOn`.

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": false
}
```

## `POST /api/clear`

Clears all set pixels on the display.

## `POST /api/invert`

Inverts the display, or uninverts if it is already inverted, and returns the new value of `inverted`.  
To get the current invertedness, use `GET /api/state`.

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": true
}
```

## `POST /api/flip`

Flips the display either horizontally or vertically, or unflips if it is already flipped, and returns the new value of `hFlipped` or `vFlipped`.  
To get the current flipped state, use `GET /api/state`.

`axis` must be either `"h"` or `"v"`.

**Example request:**

```json
{
    "axis": "h"
}
```

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": true
}
```

## `POST /api/contrast`

Sets the display contrast and returns the new value of `contrast`.

**Example request:**

```json
{
    "contrast": 170
}
```

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": 170
}
```

## `POST /api/offset`

Sets the display offset and returns the new value of `offset`.

**Example request:**

```json
{
    "offset": 15
}
```

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": 15
}
```

## `POST /api/pixel`

Turns a pixel on or off at the given coordinates and returns the new state of the pixel.

**Example request:**

```json
{
    "x": 30,
    "y": 8,
    "on": true
}
```

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": true
}
```

## `GET /api/buffer`

Returns the display buffer as a byte array.

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": [0, 0, 0, ...]
}
```

## `POST /api/buffer`

Sets the display buffer. To verify the contents of the buffer, call `GET /api/buffer`.

**Example request:**

```json
{
    "width": 128,
    "height": 64,
    "buffer": [0, 0, 0, ...]
}
```

## `POST /scroll/start`

Starts scrolling the display and returns the new value of `scrolling`.

When `left` is true, the display scrolls to the left; otherwise, to the right.  
`offset`, `rows` and `step` are only useful when `vertical` is true.  
`speed` can be one of:

 - `0`: Scroll by one pixel every 5 frames
 - `1`: Scroll by one pixel every 64 frames
 - `2`: Scroll by one pixel every 128 frames
 - `3`: Scroll by one pixel every 256 frames
 - `4`: Scroll by one pixel every 3 frames
 - `5`: Scroll by one pixel every 4 frames
 - `6`: Scroll by one pixel every 25 frames
 - `7`: Scroll by one pixel every 2 frames

**Example request:**

```json
{
    "vertical": true,
    "left": false,
    "startPage": 0,
    "endPage": 7,
    "offset": 0,
    "rows": 64,
    "speed": 2,
    "step": 1
}
```

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": true
}
```

## `POST /scroll/stop`

Stops scrolling the display and returns the new value of `scrolling`.

**Example response:**

```json
{
    "ok": true,
    "message": null,
    "result": false
}
```