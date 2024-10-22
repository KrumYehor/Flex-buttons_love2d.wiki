  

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
       --[[
            Gets id of the button.
            @return number
        ]]
        button:getID()

        --[[
            Gets the layer number where the button is located.
            @return number: the layer number of the button.
        ]]
        button:getLayer()

        -- Position Methods

        --[[
            Gets the current position of the button.
            @return table: {x = number, y = number} representing the button's position.
        ]]
        button:getPosition()

        --[[
            Sets the position of the button.
            @param x number: the new x-coordinate.
            @param y number: the new y-coordinate.
        ]]
        button:setPosition(x, y)

        -- Individual X and Y Coordinate Methods

        --[[
            Sets the x-coordinate of the button.
            @param x number: the new x-coordinate.
        ]]
        button:setX(x)

        --[[
            Gets the x-coordinate of the button.
            @return number: the current x-coordinate of the button.
        ]]
        button:getX()

        --[[
            Sets the y-coordinate of the button.
            @param y number: the new y-coordinate.
        ]]
        button:setY(y)

        --[[
            Gets the y-coordinate of the button.
            @return number: the current y-coordinate of the button.
        ]]
        button:getY()

        -- Vertex Methods

        --[[
            Gets the vertices of the button (for polygon types).
            @return table: a table containing the vertices of the button.
        ]]
        button:getVertex()

        --[[
            Sets the vertices of the button (for polygon types).
            @param vertex table: a table containing the new vertices for the button.
        ]]
        button:setVertex(vertex)

        -- Size Methods

        --[[
            Gets the size of the button.
            @return table: {width = number, height = number} representing the button's size.
        ]]
        button:getSize()

        --[[
            Sets the size of the button.
            @param w number: the new width.
            @param h number: the new height.
        ]]
        button:setSize(w, h)

        -- Height and Width Methods

        --[[
            Gets the height of the button.
            @return number: the current height of the button.
        ]]
        button:getHeight()

        --[[
            Sets the height of the button.
            @param h number: the new height.
        ]]
        button:setHeight(h)

        --[[
            Gets the width of the button.
            @return number: the current width of the button.
        ]]
        button:getWidth()

        --[[
            Sets the width of the button.
            @param w number: the new width.
        ]]
        button:setWidth(w)

        -- Radius Methods (for circular buttons)

        --[[
            Gets the radius of the button (for circular types).
            @return number: the current radius of the button.
        ]]
        button:getRadius()

        --[[
            Sets the radius of the button (for circular types).
            @param r number: the new radius.
        ]]
        button:setRadius(r)

        -- Enable/Disable Methods

        --[[
            Disables  all buttons
            This will turn off hover and clicked states, 
            and will call UnHover if some button currently has a hover state active.
        ]]
        button:disable()

        --[[
            Enables all buttons
        ]]
        button:enable()

        -- Point Checking Methods
