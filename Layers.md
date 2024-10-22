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
