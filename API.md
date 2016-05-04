### GET /
> return status

- req = n/a
- res = see below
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

- req = [rainbow]
- res = return status 200 or 400

### PUT /color/:red/:green/:blue
> set or change color by RGB

- req = :red, :green, :blue should be 0-255
- res = return status 200 or 400

### PUT /color/:hex
> set or change color by hex code

- req = :hex should be '0-f' and 3 or 6 length such as 'aaa' or 'efefef' without '#'
- res = return status 200 or 400

### PUT /count/:num
> set LED count

- req = :num should be 1 to max of your leds
- res = return status 200 or 400