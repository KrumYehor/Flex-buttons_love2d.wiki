### Scaling and Translating

Scaling and translating affect all buttons across all layers.

---

#### Scaling

- `buttons:setScale(x)`  
  Sets the scaling factor for all buttons. The default scale value is `1`.

- `buttons:getScale()`  
  Retrieves the current scaling factor.

```lua
buttons:setScale(x)  -- Set the scale for all buttons
local currentScale = buttons:getScale()  -- Get the current scale value
```

```lua
buttons:setTranslate(x, y)  -- Set both X and Y translation offsets
local translate = buttons:getTranslate()  -- Get the current translation offsets
local translateX = buttons:getTranslateX()  -- Get the X translation offset
local translateY = buttons:getTranslateY()  -- Get the Y translation offset
buttons:setTranslateX(x)  -- Set the X translation offset
buttons:setTranslateY(y)  -- Set the Y translation offset
```
