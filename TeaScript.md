# TeaScript

A small C#-flavored language built for the engine (hand-written lexer, parser,
tree-walk interpreter). Scripts hot-reload without recompiling the game.

## Syntax (what exists today)

```javascript
let speed = 0.0

fn start() {
    log("ready")
}

fn update() {
    let dt = getDeltaTime()
    speed = speed + dt
    if (speed > 5.0) {
        log("fast: " + speed)
    }
    uiText("Speed: " + speed, 20.0, 45.0, "TopLeft", 1.0, 1.0, 1.0, 1.0)
}
```

- `let` variables, `fn` functions, `if`/`else`, `while`, `return`
- `true`/`false`, `and`/`or`/`not`, `+ - * / % == != < > <= >=`
- `+` concatenates strings; arrays with read-only `arr[i]`
- Calls look like `name(args)` — no method/dot syntax
- No `for` loops (use `while`), no classes, no modules/imports
- Infinite loops and runaway recursion are killed by step (10k) and depth (128) limits

## Lifecycle

Attach a `.tea` asset to an entity. The engine calls, per entity:

- `start()` — once when play begins
- `update()` — every rendered frame
- `fixedUpdate()` — every 60 Hz physics step

## Useful bindings (subset)

| Area | Functions |
|------|-----------|
| Frame | `getDeltaTime()`, `log(msg)` |
| Transform | `getPositionX/Y/Z()`, `getVelocityX/Y/Z()`, `setVelocity()`, `addForce()`, `move()`, `destroy()` |
| Math | `sqrt/sin/cos/min/max/floor/ceil()` |
| UI | `uiPanel()`, `uiText()`, `uiButton()`, `uiProgressBar()`, `loadScene()` |
| Vehicle | `getWheelGrounded(i)`, `setThrottle/Brake/Steer()`, `setWheelBone()`, `setBodyBone()`, `setWheelPosition()`, `setDriveWheels()`, `setSteerWheels()`, `refreshBones()` |
| Lobby (EOS) | `login()`, `hostLobby()`, `joinLobby()`, `searchLobbies()`, `startCountdown()`, `leaveLobby()` |

Full list lives in `TeaScriptSystem.cs` (~87 registered functions).

## Examples in-tree

- `car_system.tea` — speed HUD + wheel-ground check (minimal template)
- `Assets/nfs_car_setup.tea` — one-time wheel/bone setup in `start()`
- `Assets/lobby.tea` — full lobby UI flow (login → host/join → countdown)
