    --this function will be caled whith every existing button in normal order by layers and buttons id and reversed whith 
    -- self here is the main table buttons

    -- This function will be called for every existing button in normal order by layers and button IDs.
    -- The function signature is:
    --     func(self, layer_key, button_id, button)
    -- where `self` refers to the main buttons table, `layer_key` is the key of the current layer, 
    -- `button_id` is the identifier for the button, and `button` is the button object itself.

    for_buttons = func(self  ,layer_key,buttons_id,button )

    -- Main Update Cycle Methods
    buttons:mainUpdateCycle(for_buttons)       
    buttons:mainUpdateCycleReversed(for_buttons) 

    -- Checking if a point is within the button's border 
    -- If notScaleTranslate is true, the x and y coordinates will not be adjusted 
    -- to account for scaling or translation relative to the window.
    button:isPointInBorder(xm, ym, notScaleTranslate)

    -- Checking if a point is within the button's body
    -- If notScaleTranslate is true, the x and y coordinates will not be adjusted 
    -- to account for scaling or translation relative to the window.
    button:isPointInBody(xm, ym, notScaleTranslate)

---------------------
-- Check is button has some type of fucntion
---------------------
-- is button has functions that realted to border :bool
---@return boolean
function buttons.methods:hasBorderCallback()
    if (self.BorderUnHover or  self.WhileBorderHover or  self.BorderHover or self.ClickBorder or self.WhileBorderPressed  or self.ReleaseBorder or self.Scroll ) then return true end
end
-- is button has funcs like hover unhover clicks that related to button body :bool
---@return boolean
function buttons.methods:hasBodyCallback()
    if (self.UnHover or  self.WhileHover or  self.BorderHover  or  self.Hover or self.Click  or self.WhilePressed or self.Release) then
        return true
    end-- while pressed 
end

----------