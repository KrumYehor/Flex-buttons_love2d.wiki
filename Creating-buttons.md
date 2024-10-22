

    -- Create a circular button at position (x, y) with` a specified radius.
    local buttonCircle = buttons:newCircle(x, y, radius)

    -- Create a rectangular button at position (x, y) with specified width (w) and height (h).
    -- Note: Both width and height must be non-negative; otherwise, an error will be thrown.
    local buttonRect = buttons:newRect(x, y, w, height)

    -- Define a table of vertices for a polygon button.
    -- The format is {x1, y1, x2, y2, x3, y3, ..., xn,` `yn}.
    local vertex_table = { 0, 0, 10, 0, 10, 10, 0, 10 }

    -- Create a polygonal button at position (x, y) using the defined vertex table.
    local newPoly = button:newPoly(x, y, vertex_table)
