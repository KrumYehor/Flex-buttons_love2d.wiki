


## Important Note
**Avoid calling `self:del()` on both `unhover` and `hover` (for both border and body) within the same button.** 

Doing so can lead to a stack overflow since the `:del()` method triggers the `unhover` and `unhover border` callbacks if the button is hovered. 


## Callback Descriptions
#### All xm,ym,dx,dy in callbacks adaptated to scale and translate
### BorderHover

```lua
-- BorderHover(self, xm, ym, dx, dy)
-- Called every frame when the mouse is over the button border.
button:setBorderHover(function (self, xm, ym, dx, dy)
    -- Example: Change border color when hovered
    print("Mouse is over the button border at:", xm, ym)
end)
```

### BorderUnHover

```lua
-- BorderUnHover(self, xm, ym, dx, dy)
-- Called once when the mouse leaves the button border.
button:setBorderUnHover(function (self, xm, ym, dx, dy)
    -- Example: Reset border color when not hovered
    print("Mouse left the button border.")
end)
```

### WhileBorderHover

```lua
-- WhileBorderHover(self, xm, ym, dx, dy)
-- Called every frame while the cursor is hovering over the button border.
button:setWhileBorderHover(function (self, xm, ym, dx, dy)
    -- Example: Show tooltip while hovering
    print("Hovering over button border.")
end)
```

### WhileBorderPressed

```lua
-- WhileBorderPressed(self, xm, ym, dx, dy)
-- Called every frame while the button border is pressed, even if the mouse leaves the button.
button:setWhileBorderPressed(function (self, xm, ym, dx, dy)
    -- Example: Change border color to indicate press
    print("Button border is pressed.")
end)
```

### Hover

```lua
-- Hover(self, xm, ym, dx, dy)
-- Called once when the mouse enters the button area.
button:setHover(function (self, xm, ym, dx, dy)
    -- Example: Change button color on hover
    print("Mouse entered the button area.")
end)
```

### WhileHover

```lua
-- WhileHover(self, xm, ym, dx, dy)
-- Called every frame while the mouse is over the button.
button:setWhileHover(function (self, xm, ym, dx, dy)
    -- Example: Update button animation while hovered
    print("Mouse is over the button.")
end)
```

### WhilePressed

```lua
-- WhilePressed(self, xm, ym, dx, dy)
-- Called every frame when the button is pressed, even if the mouse leaves the button.
button:setWhilePressed(function (self, xm, ym, dx, dy)
    -- Example: Change button state while pressed
    print("Button is being pressed.")
end)
```

### UnHover

```lua
-- UnHover(self, xm, ym, dx, dy)
-- Called once when the mouse leaves the button area.
button:setUnHover(function (self, xm, ym, dx, dy)
    -- Example: Reset button color when not hovered
    print("Mouse left the button area.")
end)
```

### Click & Release Callbacks
### Important Reminder

**Do not call the `click` (border) without a corresponding `release` (border).** 

Failing to do so will lead to errors, and the functions will not work properly without each other.

#### BorderClick

```lua
-- BorderClick(self, xm, ym, button, istouch, presses )
-- Called once when the mouse clicks on the button border.
button:setBorderClick(function (self, xm, ym, button)
    -- Example: Trigger action when clicking the border
    print("Clicked on button border.")
end)
```

#### Click

```lua
-- Click(self, xm, ym, button, istouch, presses )
-- Called once when the mouse clicks inside the button.
button:setClick(function (self, xm, ym, button)
    -- Example: Trigger action when clicking inside the button
    print("Button clicked.")
end)
```

#### Release

```lua
-- Release(self, xm, ym, button, istouch, presses )
-- Called once when the mouse releases a button inside the button's area.
button:setRelease(function (self, xm, ym, button)
    -- Example: Trigger action when the button is released
    print("Button released.")
end)
```

#### BorderRelease

```lua
-- BorderRelease(self, xm, ym, button, istouch, presses )
-- Called once when the mouse releases a button on the button's border.
button:setBorderRelease(function (self, xm, ym, button)
    -- Example: Trigger action when release occurs on the border
    print("Released on button border.")
end)
```

### Mouse Movement Callbacks

#### WhileMoves

```lua
-- WhileMoves(self, xm, ym, dx, dy, istouch)
-- Called every time the mouse moves.
button:setWhileMoves(function (self, xm, ym, dx, dy, istouch)
    -- Example: Update position or state based on mouse movement
    print("Mouse moved to:", xm, ym)
end)
```

### Scroll Callback

```lua
-- Scroll(dxm, dym)
-- Called every time the user scrolls, capturing the scroll direction and amount.
button:setScroll(function (dxm, dym)
    -- Example: Trigger action based on scroll direction
    print("Scrolled with dx:", dxm, "dy:", dym)
end)
```

### Setting Callbacks

```lua
-- To set a callback for the WhilePressed event:
button:setWhilePressed(function ()
    print("I'm being pressed")
end)

-- To remove the callback:
button:removeWhilePressed()
```
