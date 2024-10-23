### Creating Buttons

Create a circular button at position `(x, y)` with a specified radius:
```lua
buttons:newCircle(x, y, radius)
```
Create a rectangular button at position `(x, y)` with specified width `(w)` and height `(h)`.
-- Note: Both width and height must be non-negative; otherwise, an error will be thrown.
```lua
buttons:newRect(x, y, w, height)
```
Create a polygonal button at position `(x, y)` using the table:
```lua
buttons:newPoly(x, y, { 0, 0, 10, 0, 10, 10, 0, 10 })
```
Delete button 
```lua
button:del()
```


### Button State Management Methods

#### State Check Methods

#### `button:isBorderHover()`
Checks if the button has a hover border state.
- **Returns**: `boolean` - `true` if the hover border state is active, `false` otherwise.
  
  **Note**: Only one button can have the hover or hover border state active at a time.

#### `button:isHover()`
Checks if the button is hovered.
- **Returns**: `boolean` - `true` if the hover state is active, `false` otherwise.
  
  **Note**: Only one button can have the hover or hover border state active at a time.

#### `button:isPressed()`
Checks if the button is currently pressed.
- **Returns**: `table` - `{1 = false, 2 = false, 3 = false}` representing pressed states similar to `mouse.pressed`.

#### `button:isBorderPressed()`
Checks if the button is pressed on its border.
- **Returns**: `table` - `{1 = false, 2 = false, 3 = false}` representing pressed states similar to `mouse.pressed`.

#### `button:getType()`
Gets the type of the button.
- **Returns**: `number` - `1` for rectangle, `2` for circle, `3` for polygon.




### Button ID and Layer Methods

#### `button:getID()`
Gets the ID of the button.
- **Returns**: `number` - The button's unique identifier.

#### `button:getLayer()`
Gets the layer number where the button is located.
- **Returns**: `number` - The layer number of the button.


### Position Methods

#### `button:getPosition()`
Gets the current position of the button.
- **Returns**: `table` - `{x = number, y = number}` representing the button's position.

#### `button:setPosition(x, y)`
Sets the position of the button.
- **Parameters**: 
  - `x` (`number`): The new x-coordinate.
  - `y` (`number`): The new y-coordinate.


### Individual X and Y Coordinate Methods

#### `button:setX(x)`
Sets the x-coordinate of the button.
- **Parameters**: 
  - `x` (`number`): The new x-coordinate.

#### `button:getX()`
Gets the x-coordinate of the button.
- **Returns**: `number` - The current x-coordinate of the button.

#### `button:setY(y)`
Sets the y-coordinate of the button.
- **Parameters**: 
  - `y` (`number`): The new y-coordinate.

#### `button:getY()`
Gets the y-coordinate of the button.
- **Returns**: `number` - The current y-coordinate of the button.


### Vertex Methods

#### `button:getVertex()`
Gets the vertices of the button (for polygon types).
- **Returns**: `table` - A table containing the vertices of the button.

#### `button:setVertex(vertex)`
Sets the vertices of the button (for polygon types).
- **Parameters**: 
  - `vertex` (`table`): A table containing the new vertices for the button.


### Size Methods for rectangles

#### `button:getSize()`
Gets the size of the button.
- **Returns**: `table` - `{width = number, height = number}` representing the button's size.

#### `button:setSize(w, h)`
Sets the size of the button.
- **Parameters**: 
  - `w` (`number`): The new width.
  - `h` (`number`): The new height.


### Height and Width Methods for rectangles

#### `button:getHeight()`
Gets the height of the button.
- **Returns**: `number` - The current height of the button.

#### `button:setHeight(h)`
Sets the height of the button.
- **Parameters**: 
  - `h` (`number`): The new height.

#### `button:getWidth()`
Gets the width of the button.
- **Returns**: `number` - The current width of the button.

#### `button:setWidth(w)`
Sets the width of the button.
- **Parameters**: 
  - `w` (`number`): The new width.


### Radius Methods (for circular buttons)

#### `button:getRadius()`
Gets the radius of the button (for circular types).
- **Returns**: `number` - The current radius of the button.

#### `button:setRadius(r)`
Sets the radius of the button (for circular types).
- **Parameters**: 
  - `r` (`number`): The new radius.
### Example
``` lua
local buttons = require("libs.buttons.buttons") -- Load the buttons library into the 'buttons' table
local click = false
local hover = false
local button, button2, button3, button4
local w, h, r

-- Function for cyclic motion (bouncing effect)
-- This function returns a closure that bounces between the start and end values
  local function bounce(startCounter, endCounter, step)
      local counter = startCounter
      local state = true
      return function ()
        -- Increase the counter until it reaches the end value, then reverse direction
        if counter <= endCounter and state then
          counter = counter + step
        elseif counter >= endCounter and state then
          state = false
        end
        -- Decrease the counter until it reaches the start value, then switch back
        if not state and counter >= startCounter then
          counter = counter - step
        end
        -- Switch direction if the counter falls below the start value
        if not state and counter <= startCounter then
          state = true
        end

        return counter
      end
  end

-- Bouncing functions with different ranges and steps
local bounce1 = bounce(50, 100, 1)
local bounce2 = bounce(50, 100, 0.5)
local bounce3 = bounce(550, 600, 0.5)
local bounce4 = bounce(1, 60, 1)
local bounce5 = bounce(100, 150, 1)

function love.load()
    -- Toggle debug mode to display button borders and figures
    buttons:toggleDebug()
    buttons:toggleDebug()
    buttons:toggleDebug()
    buttons:toggleDebug()
    -- Set buttons layer (to manage rendering order)
    buttons:setLayer(5)

    -- Create rectangular and circular buttons with different sizes and coordinates
    button = buttons:newRect(380, 400, 80, 210)
    button2 = buttons:newCircle(550, 200, 40)
    button3 = buttons:newRect(550, 350, 80, 80)
    button4 = buttons:newPoly(700, 400, {0, 0, 50, 50, 100, 0})

    -- Set a border hover function (required for border functionality)
    button:setBorderHover(function () end)
end

function love.update(dt)
    -- Update button states, including hover and press status

    -- Check if the button's border is hovered
    if button:isBorderHover() then
      hover = "hover border"
    end
    -- Check if the button itself is hovered
    if button:isHover() then
      hover = "hover"
    end

    -- Apply bounce motion to the button's width and height
    button:setWidth(bounce1())
    button:setHeight(bounce2())

    -- Check if the button's body or border is pressed
    local isPressed = button:isPressed()
    local isBorderPressed = button:isBorderPressed()
    if isPressed[1] or isPressed[2] or isPressed[3] then
      click = "body"
    end
    if isBorderPressed[1] or isBorderPressed[2] or isBorderPressed[3] then
      click = "border"
    end

    -- Apply bounce motion to button2's X-coordinate
    local b3result = bounce3()
    button2:setX(b3result)

    -- Store the original radius of button2 if not already stored
    if not r then
      r = button2:getRadius()
    end
    -- Adjust the radius of button2 based on the bouncing effect
    button2:setRadius(r + b3result - 550)

    -- Apply bounce motion to button3's Y-coordinate
    button3:setY(bounce3())

    -- Store the original size of button3 if not already stored
    if not w and not h then
      w, h = button3:getSize()
    end
    -- Adjust the size of button3 based on the bounce effect
    local b5result = bounce5()
    button3:setSize(w + b5result, h + b5result)

    -- Apply bounce motion to button4's vertices (for polygonal button)
    local b4result = bounce4()
    local vertices = button4:getVertex()

    -- Modify vertices depending on the bounce state
    if b4result < 30 then
      for k, p in pairs(vertices) do
        vertices[k] = p + 1
      end
    else
      for k, p in pairs(vertices) do
        vertices[k] = p - 1
      end
    end
    button4:setVertex(vertices)

    -- Update all buttons to ensure interactivity
    buttons:updateMain()
end

function love.draw()
    -- Render all buttons
    buttons:draw()

    -- Display hover and click status if they are active
    if hover then
      love.graphics.print("button hover: " .. hover, 300, 300)
    end

    if click then
      love.graphics.print("button pressed: " .. click, 300, 320)
    end

    -- Display button information such as ID, type, layer, and size
    love.graphics.print("ID: " .. button:getID(), 300, 340)
    love.graphics.print("type: " .. button:getType(), 300, 360)
    love.graphics.print("layer: " .. button:getLayer(), 300, 380)
    love.graphics.print("Width: " .. button:getWidth(), 300, 400)
    love.graphics.print("Height: " .. button:getHeight(), 300, 420)

    -- Reset hover and click states for the next frame
    click = nil
    hover = nil
end

---------------------
--- Set up input update functions
--- Keep mouse click and release handling together to avoid input issues.
---------------------

function love.mousepressed(xm, ym, button, istouch)
  -- Trigger click callbacks when the mouse is pressed
  buttons:updateMouseClick(xm, ym, button)
end

function love.mousereleased(xm, ym, button)
  -- Trigger release callbacks when the mouse is released
  buttons:updateMouseRelease(xm, ym, button)
end

```

