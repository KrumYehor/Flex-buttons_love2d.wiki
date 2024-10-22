### Button Layer Management

Button layers allow you to manage groups of buttons. Each layer is essentially a list where the key is the button ID and the value is the button object. Below are functions to enable, disable, retrieve, and manage layers.

---

#### Disable and Enable All Buttons in a Layer

- `buttons:disableLayer(layerNumber)`  
  Disables all buttons in the specified layer.

- `buttons:enableLayer(layerNumber)`  
  Enables all buttons in the specified layer.

```lua
local layerNumber = 1  -- Example layer number
buttons:disableLayer(layerNumber)  -- Disable a specific layer
buttons:enableLayer(layerNumber)   -- Enable a specific layer
