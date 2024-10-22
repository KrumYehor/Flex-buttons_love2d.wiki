Button Layer Management

Button layers allow you to manage groups of buttons. Each layer is essentially a list where the key is the button ID and the value is the button object. Below are functions to enable, disable, retrieve, and manage layers.

Disable and Enable All Buttons in a Layer

- buttons:disableLayer(layerNumber)
  Disables all buttons in the specified layer.

- buttons:enableLayer(layerNumber)
  Enables all buttons in the specified layer.

local layerNumber = 1  -- Example layer number
buttons:disableLayer(layerNumber)  -- Disable a specific layer
buttons:enableLayer(layerNumber)   -- Enable a specific layer

Get Layers Information

- local layers = buttons:getLayers()
  Returns a list of all layers, where each layer contains button objects.

local layers = buttons:getLayers()
-- layers format: { btn_object, btn_object, ... }

Layer Management

- buttons:getLayerByID(layerID)
  Retrieves the layer by its ID if it exists.

- buttons:checkLayer(layerID)
  Checks if a layer exists by its ID.

- buttons:delLayer(layerID)
  Deletes a layer by its ID.

- local currentLayer = buttons:getCurrentLayerID()
  Returns the currently active layer ID.

- buttons:setLayer(layerID)
  Sets and/or creates the active layer by ID.

local layerID = 1  -- Example layer ID
local layerByID = buttons:getLayerByID(layerID)  -- Get a layer by its ID
local layerCheck = buttons:checkLayer(layerID)   -- Check if a layer exists
buttons:delLayer(layerID)  -- Delete a layer by its ID

local currentLayer = buttons:getCurrentLayerID()  -- Get the currently active layer ID
buttons:setLayer(layerID)  -- Set or create the active layer by ID
