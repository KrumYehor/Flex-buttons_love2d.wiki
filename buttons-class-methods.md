
-- Use this function to toggle the debug drawing state of the buttons.
-- Call this function to switch between normal and debug modes.
    buttons:toggleDebug()

--------------
----  Class methods 
------------------------


    function love.graphics.draw()
        buttons:draw() -- draw all button and debug data 
    end
    -- updateMain: The main update cycle for buttons, processing mouse hover, click, and scroll events.
    function love.update(dt)
        -- main update no callback will work with out this
        bbt:updateMain(dt)
    end
    -- updateMouseScroll: Updates the state of buttons in response to mouse scrolling.
    function love.wheelmoved(xwd, ywd)   
        bbt:updateMouseScroll( xwd, ywd) -- calls wheelscroll callbackc
    end
    
    -- updateMouseClick: Updates the state of buttons upon mouse clicks.
    function love.mousepressed(xm, ym, button, istouch)
        bbt:updateMouseClick(xm, ym, button) -- calls click callbackcs
    
    end

    -- updateMouseMoves: Updates the state of buttons as the mouse moves.
    function love.mousemoved( xm, ym, dx, dy, istouch )
        bbt:updateMouseMoves( xm, ym, dx, dy, istouch) -- calls while moves  callbackcs
    end

    -- Mouse Release Update
    -- Updates the state of buttons when a mouse release event occurs.
    function love.mousereleased(xm, ym, button)
        buttons:updateMouseRelease(xm, ym, button)-- calls release  callbackcs
    end

    -- Disable and Enable all Buttons
    buttons:disable() -- Disable all buttons.
    buttons:enable() -- Enable all buttons.
