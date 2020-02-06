Welcome to the api wiki!

There are two methods.

## `POST /url`
Takes in a JSON object in the body with form:
```json
{
    "url": "..."
}
```

## `GET /url`
Will return a JSON object with the url:
```json
{
    "url": "..."
}
```

## Timing
If 30 seconds have past without a `POST` the api will send an email that the device is down.