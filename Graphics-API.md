Here you will find documentation for the graphics API endpoints, located under `/graphics`.

## `POST /graphics/text`

Draws the given text on the display.

`font` must be one of `"cp437"`, `"cp850"`, or `"cp1252"`.

**Example request:**

```json
{
    "x": 0,
    "y": 0,
    "text": "Hello world!",
    "font": "cp437"
}
```

## `POST /graphics/image`

Draws the given image on the display. Requires a multipart file upload along with the JSON request body.

`width` and `height` must be non-zero.

**Example request:**

```json
{
    "x": 0,
    "y": 0,
    "width": 128,
    "height": 64
}
```

## `POST /graphics/line`

Draws a line on the display.

**Example request:**

```json
{
    "x0": 3,
    "y0": 8,
    "x1": 40,
    "y1": 22
}
```

## `POST /graphics/rectangle`

Draws a rectangle on the display.

`width` and `height` must be non-zero.

**Example request:**

```json
{
    "x": 3,
    "y": 8,
    "width": 40,
    "height": 22,
    "filled": false
}
```

## `POST /graphics/arc`

Draws an arc on the display.

`radius` must not be a negative number.

**Example request:**

```json
{
    "x": 19,
    "y": 19,
    "radius": 16,
    "startAngle": 0,
    "endAngle": 45
}
```

## `POST /graphics/circle`

Draws a circle on the display. This is equivalent to calling `POST /graphics/arc` with a `startAngle` of 0 and an `endAngle` of 360.

`radius` must not be a negative number.

**Example request:**

```json
{
    "x": 19,
    "y": 19,
    "radius": 16
}
```
