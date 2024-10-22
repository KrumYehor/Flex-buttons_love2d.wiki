#### Max Quantity of Layers and Buttons in a Layer

Throws an error if the number exceeds the maximum allowed.

- `buttons:setMaxQuantityLayers(x)`  
  Sets the maximum number of layers allowed.

- `buttons:getMaxQuantityLayers()`  
  Retrieves the maximum number of layers allowed. The default is 400.

- `buttons:setMaxQuantityButtonsInLayer(x)`  
  Sets the maximum number of buttons allowed in a layer.

- `buttons:getMaxQuantityButtonsInLayer()`  
  Retrieves the maximum number of buttons allowed in a layer. The default is 4000.

#### Examples
```lua
 local buttons = require("libs.buttons.buttons") -- loading library to table

 function love.load()
  buttons:setMaxQuantityLayers(2) 
  buttons:setLayer(1) 
  buttons:setLayer(3) 
  buttons:setLayer(5) -- throws error

 end
```

```lua
 local buttons = require("libs.buttons.buttons") -- loading library to table\

 function love.load()
 buttons:setMaxQuantityLayers(1) 
 buttons:setMaxQuantityButtonsInLayer(2)

 print(buttons:getMaxQuantityLayers()) -- 1
 print(buttons:getMaxQuantityButtonsInLayer()) -- 2

 buttons:newCircle(200,200,40)  
 buttons:newCircle(200,350,40)  
 buttons:newCircle(200,400,40) -- throws error

end
 end
```