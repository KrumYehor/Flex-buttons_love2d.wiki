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

- `buttons:setTranslate(x, y)`  
  Sets the transalting factor for all buttons.

- ` buttons:getTranslate()`  
  Retrieves the current  transalting factor for x and y.

- `buttons:setTranslateX(x)`  
  Sets the transalting factor x for all buttons.

- ` buttons:getTranslateX()`  
  Retrieves the current  transalting factor for x .

- `buttons:setTranslateY(y)`  
  Sets the transalting factor x for all buttons.

- ` buttons:getTranslateY()`  
  Retrieves the current  transalting factor for y.

#### Example

```lua
function love.load()
  bbt = require("libs.buttons.buttons") -- Load the buttons library into a table
  bbt:setLayer(1) -- Set the layer for the next button to be created
  bbt:toggleDebug() -- Enable debug mode to display debug data and shapes
  bbt:newCircle(400, 400, 40) -- Create a new circle button at coordinates (400, 400) with a radius of 40
  bbt:setLayer(2) -- Change to a different layer for subsequent button creations
  bbt:newCircle(500, 500, 40) -- Create a second circle button at coordinates (500, 500) with a radius of 40
end

function love.update(dt)
  local x, y = bbt:getTranslate() -- Retrieve the current position of the button in layers
  -- Check if the x-coordinate is less than 500; if so, move the button right by 10 units, otherwise reset its x-coordinate to -100
  if (x < 500) then   
    bbt:setTranslateX(x + 10)  
  else    
    bbt:setTranslateX(-100)  
  end
end

function love.draw()
  bbt:draw() -- Render the buttons on the screen
end


```
