    
#### Check is button has some type of fucntion

##### Is button has functions that realted to border :bool

```lua 
button_object:hasBorderCallback()
```

##### Is button has funcs like hover unhover clicks that related to button body :bool
```lua 
button_object:hasBodyCallback()
```

#### Main Update Cycle Methods
-- Executes the provided function `func` for every button across all layers, ordered by their layer ID and button ID.
-- The function signature is:
--     func(self, layer_key, button_id, button)
 Where:

- `self`: Refers to the main `buttons` table.
- `layer_key`: The key of the current layer.
- `button_id`: The identifier for the button within the layer.
- `button`: The button object.

Run the function in normal order (ascending layer and button IDs)

```lua 
buttons:mainUpdateCycle(function(self, layer_key, button_id, button) end)
```

Run the function in reverse order (descending layer and button IDs)
```lua
buttons:mainUpdateCycleReversed(function(self, layer_key, button_id, button) end)
```

Run the function in random order for each existing button
```lua
buttons:mainUpdateCycleUnsorted(function(self, layer_key, button_id, button) end)
```


#### Is point in button
Checking if a point is within the button's border 
If notScaleTranslate is true, the x and y coordinates will not be adjusted 
to account for scaling or translation relative to the window.
```lua
 button_object:isPointInBorder(xm, ym, notScaleTranslate)
```

Checking if a point is within the button's body
If notScaleTranslate is true, the x and y coordinates will not be adjusted 
to account for scaling or translation relative to the window.
```lua
 button_object:isPointInBody(xm, ym, notScaleTranslate)
```

#### Example
``` lua
local buttons = require("libs.buttons.buttons") -- Load the buttons library into the 'buttons' table
local circle_button

function love.load()
  -- Toggle debug mode twice to show figures and borders
  buttons:toggleDebug()
  buttons:toggleDebug()
  
  -- Create circular buttons with specific coordinates and radius
  a = buttons:newCircle(500, 50, 40)
  b = buttons:newCircle(500, 130, 40)
  c = buttons:newCircle(500, 210, 40)
  d = buttons:newCircle(500, 290, 40)

  print (tostring(a:hasBorderCallback())) --false

  -- Set the hover callback for each button; the border only reacts if a callback exists
  buttons:mainUpdateCycle(
    function (self, layer_key, button_id, button)
      button:setBorderHover(function() end)
    end
  )

  print (tostring(a:hasBodyCallback())) -- false
  print (tostring(a:hasBorderCallback())) -- true

  a:setHover(function ()end)
  print (tostring(a:hasBodyCallback()))-- true
  -- Coordinates for the point where buttons will be deleted
  xm, ym = 500, 500
end

function love.update(dt)
  -- Update buttons to enable hover functionality
  buttons:updateMain()
end

function love.draw()
  -- Draw buttons along with their borders
  buttons:draw()

  -- Draw the point that will be used to check button deletion
  love.graphics.setPointSize(5)
  love.graphics.points(xm, ym)

  -- Move buttons downward and delete them if they overlap the point
  buttons:mainUpdateCycle(
    function (self, layer_key, button_id, button)
      button:setY(button:getY() + 0.8)
      if button:isPointInBody(xm, ym) then
        button:del()
      end
    end
  )
  -- Increase button radius and decrease it if the point overlaps the button border
  buttons:mainUpdateCycleReversed(
    function (self, layer_key, button_id, button)
      button:setRadius(button:getRadius() + 0.05)
      if button:isPointInBorder(xm, ym) then
        button:setRadius(button:getRadius() - 0.75)
      end
    end
  )
end


```