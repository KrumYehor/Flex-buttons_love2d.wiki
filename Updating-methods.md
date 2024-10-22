- Draw all buttons and debug data. Optional.
```lua
function love.graphics.draw()
    buttons:draw()
end
```

- updateMain: The main update cycle for buttons, processing mouse hover, unhover, click, and scroll events.
```lua
function love.update(dt)
    -- Main update; no callback will work without this
    buttons:updateMain(dt)
end
```
- updateMouseScroll: Updates the state of buttons in response to mouse scrolling.

```lua
function love.wheelmoved(xwd, ywd)   
    buttons:updateMouseScroll(xwd, ywd) -- Calls scroll callback
end
```

- updateMouseMoves: Updates the state of buttons as the mouse moves.

```lua
function love.mousemoved(xm, ym, dx, dy, istouch)
    buttons:updateMouseMoves(xm, ym, dx, dy, istouch) -- Calls move callback
end
```


#### Important: Do not call mouse click without mouse release; it will cause errors.

-- updateMouseClick: Updates the state of buttons upon mouse clicks.

```lua
function love.mousepressed(xm, ym, button, istouch)
    buttons:updateMouseClick(xm, ym, button, istouch) -- Calls click callback
end
```

-- Mouse Release Update: Updates the state of buttons when a mouse release event occurs.

```lua
function love.mousereleased(xm, ym, button)
    buttons:updateMouseRelease(xm, ym, button) -- Calls release callback
end
```

