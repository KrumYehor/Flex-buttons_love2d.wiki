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


```lua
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


```lua
local buttons = require("libs.buttons.buttons") -- loading library to table\
local circle_button
function love.load()
  buttons:toggleDebug()

  buttons:setLayer(2) -- layer where button will create 

  buttons:newCircle(350,200,40)

  buttons:setLayer(1) -- layer where button will create 

  print(buttons:getCurrentLayerID()) -- 1
  circle_button = buttons:newCircle(250,200,40)
  buttons:disableLayer(1) -- disable layer one so circle become blocked 

end
function love.update(dt)
  buttons:updateMain() -- uppdate so hover will work

  local layers =  buttons:getLayers() -- getting all all layers
  local id = circle_button:getID() -- gettin button id 

  -- just to show that layer it is a table of buttons objects you can do it with circle_button
  if  layers[1] then
    local button = layers[1][id]
    button :setX( button :getX()+0.5) -- find button in layer and changing it  x 
  end

  -- press "e" to enable button
  if love.keyboard.isDown("e") then
    buttons:enableLayer(2) -- right circle active again

  end
  -- press "d" to disable button
  if love.keyboard.isDown("d") then
    buttons:disableLayer(2) -- right circle inactive 
  end
  -- press "v" to move button
  if love.keyboard.isDown("v") then
    local layer = buttons:getLayerByID(1) -- get layer 
    local id = circle_button:getID() -- gettin button id 
    -- just to show that layer it is a table of buttons objects you can do it with circle_button
    layer[id]:setX( layer[id]:getX()+5) -- find button in layer and changing it  x 
  end
    -- press "c" to move button
  if love.keyboard.isDown("c") then
    local layer = buttons:getLayerByID(1) -- get layer 
    local id = circle_button:getID() -- gettin button id 
    -- just to show that layer it is a table of buttons objects you can do it with circle_button
    layer[id]:setX( layer[id]:getX()-5) -- find button in layer and changing it  x 
  end
    -- press "s" to delete layer 1
    if love.keyboard.isDown("s") then
      if  buttons:checkLayer(1) then
        buttons:delLayer(1)
      end
    end
    -- press "x" to restore layer 1
    if love.keyboard.isDown("x") then
      if not  buttons:checkLayer(1) then
          buttons:setLayer(1) -- layer where button will create 
          circle_button = buttons:newCircle(250,200,40)
      end
    end
end
function love.draw()
  if  buttons:checkLayer(1) then
    love.graphics.print( "Layer exist",400,400)
  end
  buttons:draw()
end

```
