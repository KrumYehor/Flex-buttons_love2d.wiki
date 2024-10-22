### Button Layer Management

Button layers allow you to manage groups of buttons. Each layer is essentially a list where the key is the button ID and the value is the button object. Below are functions to enable, disable, retrieve, and manage layers.

The `layers` table looks like `{layer_id = { btn_object, btn_object... }, layer_id = { btn_object, btn_object... }, ... }`

---

#### Disable and Enable All Buttons in a Layer

- `buttons:disableLayer(layerNumber)`  
  Disables all buttons in the specified layer.

- `buttons:enableLayer(layerNumber)`  
  Enables all buttons in the specified layer.

- `buttons:getLayers()`  
  Retrieves a table of all layers with buttons.

- `buttons:getLayerByID(layerID)`  
  Retrieves a layer table like `{ btn_object, btn_object... }`.

- `buttons:checkLayer(layerID)`  
  Checks if the specified layer exists.

- `buttons:delLayer(layerID)`  
  Deletes the specified layer.

#### Active Layer Management

Active layers are used when creating new buttons.

- `buttons:getCurrentLayerID()`  
  Retrieves the active layer ID.

- `buttons:setLayer(layerID)`  
  Sets (and creates if necessary) the active layer by ID. Default is 1.
#### Example

lua
```
local buttons = require("libs.buttons.buttons") -- loading library to table
local circle_button

function love.load()
  buttons:toggleDebug()

  -- Create a button in layer 2
  buttons:setLayer(2)
  buttons:newCircle(350, 200, 40)

  -- Create a button in layer 1
  buttons:setLayer(1)
  print(buttons:getCurrentLayerID()) -- 1
  circle_button = buttons:newCircle(250, 200, 40)
  
  -- Disable layer 1, blocking interaction with buttons in this layer
  buttons:disableLayer(1)
end

function love.update(dt)
  buttons:updateMain() -- Update so hover and click detection work

  local layers = buttons:getLayers() -- Get all layers
  local id = circle_button:getID() -- Get the button's ID

  -- Modify the button's X position in layer 1 if it exists
  if layers[1] then
    local button = layers[1][id]
    button:setX(button:getX() + 0.5)
  end

  -- Press 'e' to enable layer 2
  if love.keyboard.isDown("e") then
    buttons:enableLayer(2)
  end

  -- Press 'd' to disable layer 2
  if love.keyboard.isDown("d") then
    buttons:disableLayer(2)
  end

  -- Press 'v' to move the button in layer 1 to the right
  if love.keyboard.isDown("v") then
    local layer = buttons:getLayerByID(1)
    layer[id]:setX(layer[id]:getX() + 5)
  end

  -- Press 'c' to move the button in layer 1 to the left
  if love.keyboard.isDown("c") then
    local layer = buttons:getLayerByID(1)
    layer[id]:setX(layer[id]:getX() - 5)
  end

  -- Press 's' to delete layer 1
  if love.keyboard.isDown("s") then
    if buttons:checkLayer(1) then
      buttons:delLayer(1)
    end
  end

  -- Press 'x' to restore layer 1 and create a new button
  if love.keyboard.isDown("x") then
    if not buttons:checkLayer(1) then
      buttons:setLayer(1)
      circle_button = buttons:newCircle(250, 200, 40)
    end
  end
end

function love.draw()
  -- Indicate whether layer 1 exists
  if buttons:checkLayer(1) then
    love.graphics.print("Layer exists", 400, 400)
  end
  buttons:draw()
end

```
