  

Create a circular button at position (x, y) with a specified radius.

`  local buttonCircle = buttons:newCircle(x, y, radius)`

-- Create a rectangular button at position (x, y) with specified width (w) and height (h).
-- Note: Both width and height must be non-negative; otherwise, an error will be thrown.
local buttonRect = buttons:newRect(x, y, w, height)

-- Define a table of vertices for a polygon button.
-- The format is {x1, y1, x2, y2, x3, y3, ..., xn,` `yn}.
local vertex_table = { 0, 0, 10, 0, 10, 10, 0, 10 }

-- Create a polygonal button at position (x, y) using the defined vertex table.
local newPoly = button:newPoly(x, y, vertex_table)


 -- Button Properties Overview

    -- Each button has the following properties:

    -- BORDER STATES works only if button has one fo the callbacks 

    -- IsBorderDown: A table indicating the pressed state of the button's border.
    --   - [1]: State for the left border (0 = not pressed, 1 = pressed)
    --   - [2]: State for the top border
    --   - [3]: State for the right border
    -- Example: If IsBorderDown[1] is 1, it means the left border is currently pressed.

    -- IsBorderHover: A boolean indicating whether the mouse is hovering over the button's border.
    --   - true: The mouse is hovering over the border, triggering border hover events.
    --   - false: The mouse is not hovering over the border.

    -- IsDown: A table indicating whether the button is currently pressed.
    --   - [1]: State for the left mouse button (0 = not pressed, 1 = pressed)
    --   - [2]: State for the right mouse button
    --   - [3]: State for the middle mouse button
    -- Example: If IsDown[1] is 1, it means the left mouse button is currently pressed.

    -- Disabled: A boolean indicating whether the button is disabled.
    --   - true: The button is disabled and will not respond to interactions.
    --   - false: The button is active and can respond to interactions.

    -- IsHover: A boolean indicating whether the mouse is currently hovering over the button.
    --   - true: The mouse is hovering over the button, triggering hover-related events.
    --   - false: The mouse is not hovering over the button.

    -- layer: The current layer of the button, determining its priority in event handling.
    --   - Lower layer IDs have higher priority over higher layer IDs.

    -- id: A unique identifier for the button, used for distinguishing it from other buttons.
    --   - The id also functions as a priority; lower id values indicate higher priority in event processing.

    -- x: The x-coordinate of the button's position in the graphical interface.

    -- y: The y-coordinate of the button's position in the graphical interface.

    -- type: A number representing the type of the button, indicating its shape.-
        -- - 1: Rectangle
        -- - 2: Circle
        -- - 3: Polygon
    ----------------------------------------    
    -- You can access and modify these properties using the provided methods in the library.


    button:del() -- deletes button 

    --[[ 
        Important: Callbacks will not function unless updateMain() is invoked.
        In every callback, the button object is accessible as 'self'. you also can acces main table by using self.buttons  (self.buttons == buttons)
        Note: The 'xm' and 'ym' values are already scaled and translated, so they will always work correctly.
    ]]

    -- Button State Management Methods

    -- State Check Methods
        --[[
            Checks if the button has a hover border state.
            @return boolean: true if the hover border state is active, false otherwise.
            Note: Only one button can have the hover or hover border state true at a time.
        ]]
        button:isBorderHover()

        --[[
            Checks if the button is hovered.
            @return boolean: true if the hover state is active, false otherwise.
            Note: Only one button can have the hover or hover border state true at a time.
        ]]
        button:isHover()

        --[[
            Checks if the button is currently pressed.
            @return table: {1 = false, 2 = false, 3 = false} representing pressed states similar to mouse.pressed.
        ]]
        button:isPressed()

        --[[
            Checks if the button is pressed on its border.
            @return table: {1 = false, 2 = false, 3 = false} representing pressed states similar to mouse.pressed.
        ]]
        button:isBorderPressed()

        --[[
            Gets the type of the button.
            @return number: 1 for rectangle, 2 for circle, 3 for polygon.
        ]]
        button:getType()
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


### Size Methods

#### `button:getSize()`
Gets the size of the button.
- **Returns**: `table` - `{width = number, height = number}` representing the button's size.

#### `button:setSize(w, h)`
Sets the size of the button.
- **Parameters**: 
  - `w` (`number`): The new width.
  - `h` (`number`): The new height.


### Height and Width Methods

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

