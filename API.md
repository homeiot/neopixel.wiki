## API 

### GET /
> return status

#### Response
```javascript
{
name: "neopixel",
version: "0.0.0",
theme: "rainbow",
count: 20,
isRunning: "theme"
}
```

### PUT /theme/:name
> set or change theme to :name
#### Themes
- rainbow

#### Response status 200 or 400

### PUT /count/:num
> set LED count

#### :num should be 1 to max of your leds

#### Response status 200 or 400