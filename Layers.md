Layer basicaly just a list where key is button id and value button object

    -- Disable and Enable all buttons in layer
    local layerNumber = 1 -- Example layer number.
    buttons:disableLayer(layerNumber) -- Disable a specific layer.
    buttons:enableLayer(layerNumber) -- Enable a specific layer.

    -- Get Layers Information
    `local layers = buttons:getLayers() -- Get a list of all layers with buttons`
    -- return table like : { btn_object,btn_object... }... }

    -- Layer Management
    `local layerID = 1 -- Example layer ID.`
    `local layerByID = buttons:getLayerByID(layerID)` -- Get a layer by its ID if it exist.  { btn_object,btn_object... }
    `local layerCheck = buttons:checkLayer(layerID)` -- Check if a layer exists.
    buttons:delLayer(layerID) -- Delete a layer by its ID.
    local currentLayer = buttons:getCurrentLayerID() -- Get the currently active layer id.
    buttons:setLayer(layerID) -- Set and/or create the active layer by ID .
