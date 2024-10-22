
##     -- Callback Descriptions
        -- BorderHover(self,xm, ym, dx, dy)
        -- Called every frame when the mouse is over the button border.
        button:setBorderHover(function (self,xm, ym, dx, dy)
            -- Example: Change border color when hovered
            print("Mouse is over the button border at:", xm, ym)
        end)

        -- BorderUnHover(self,xm, ym, dx, dy)
        -- Called once when the mouse leaves the button border.
        button:setBorderUnHover(function (self,xm, ym, dx, dy)
            -- Example: Reset border color when not hovered
            print("Mouse left the button border.")
        end)

        -- WhileBorderHover(self, xm, ym, dx, dy)
        -- Called every frame while the cursor is hovering over the button border.
        button:setWhileBorderHover(function (self,xm, ym, dx, dy)
            -- Example: Show tooltip while hovering
            print("Hovering over button border.")
        end)

        -- WhileBorderPressed(self, xm, ym, dx, dy)
        -- Called every frame while the button border is pressed, even if the mouse leaves the button.
        button:setWhileBorderPressed(function (self,xm, ym, dx, dy)
            -- Example: Change border color to indicate press
            print("Button border is pressed.")
        end)

        -- Hover(self, xm, ym, dx, dy)
        -- Called once when the mouse enters the button area.
        button:setHover(function (self,xm, ym, dx, dy)
            -- Example: Change button color on hover
            print("Mouse entered the button area.")
        end)

        -- WhileHover(self, xm, ym, dx, dy)
        -- Called every frame while the mouse is over the button.
        button:setWhileHover(function (self,xm, ym, dx, dy)
            -- Example: Update button animation while hovered
            print("Mouse is over the button.")
        end)

        -- WhilePressed(self,xm, ym, dx, dy)
        -- Called every frame when the button is pressed, even if the mouse leaves the button.
        button:setWhilePressed(function (self,xm, ym, dx, dy)
            -- Example: Change button state while pressed
            print("Button is being pressed.")
        end)

        -- UnHover(self, xm, ym, dx, dy)
        -- Called once when the mouse leaves the button area.
        button:setUnHover(function (self,xm, ym, dx, dy)
            -- Example: Reset button color when not hovered
            print("Mouse left the button area.")
        end)

        -- Click & release Callbacks (Requires updateMouseClick)

        -- BorderClick(self, xm, ym, button,istouch)
        -- Called once when the mouse clicks on the button border.
        button:setBorderClick(function (self,xm, ym, button)
            -- Example: Trigger action when clicking the border
            print("Clicked on button border.")
        end)

        -- Click(self, xm, ym, button,istouch)
        -- Called once when the mouse clicks inside the button.
        button:setClick(function (self,xm, ym, button)
            -- Example: Trigger action when clicking inside the button
            print("Button clicked.")
        end)

        -- Release(self, xm, ym, button)
        -- Called once when the mouse releases a button inside the button's area.
        button:setRelease(function (self,xm, ym, button)
            -- Example: Trigger action when the button is released
            print("Button released.")
        end)

        -- BorderRelease(self, xm, ym, button)
        -- Called once when the mouse releases a button on the button's border.
        button:setBorderRelease(function (self,xm, ym, button)
            -- Example: Trigger action when release occurs on the border
            print("Released on button border.")
        end)

        -- Mouse Movement Callbacks (Requires updateMouseMoves)

        -- WhileMoves(self, xm, ym, dx, dy, istouch)
        -- Called every time the mouse moves.
        button:setWhileMoves(function (self,xm, ym, dx, dy, istouch)
            -- Example: Update position or state based on mouse movement
            print("Mouse moved to:", xm, ym)
        end)

        -- Scroll Callback (Requires updateMouseScroll)

        -- Scroll(dxm, dym)
        -- Called every time the user scrolls, capturing the scroll direction and amount.
        button:setScroll(function (dxm, dym)
            -- Example: Trigger action based on scroll direction
            print("Scrolled with dx:", dxm, "dy:", dym)
        end)

        -- To set a callback for the WhilePressed event:
        button:setWhilePressed(function ()
            print("I'm being pressed")
        end)

        -- To remove the callback:
        button:remove"name"()

----------------------------
-------- Be aware ---------- 
----------------------------
-- Do not set self:del() on unhover AND hover (border and body) at one button 
-- it can create stack overflow because :del() calls unhover/unhover border if button hovered 
----------------------------
--------          ---------- 
----------------------------