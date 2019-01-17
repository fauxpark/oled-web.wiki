This is the API reference for oled-web.

All endpoints return JSON objects containing the success or failure of the request, an optional message indicating the failure reason, and an optional result object if the request succeeded.

**An example success response:**

```json
{
    "ok": true,
    "message": null,
    "result": "Some object"
}
```

**An example failure response:**

```json
{
    "ok": false,
    "message": "Display has not been initialised",
    "result": null
}
```
