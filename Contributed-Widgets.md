* Countdown widget with icon & notification example:

```lua
-- Countdown widget
icons_dir = require("lain.helpers").icons_dir
countdown_normal = icons_dir .. "/countdown/countdown.png"
countdown_up = icons_dir .. "/countdown/countdown_up.png"
countdown_icon = wibox.widget.imagebox(countdown_normal)
countdown_icon:buttons(awful.util.table.join(awful.button({}, 1, function() lain.widgets.contrib.countdown:set_countdown(mypromptbox) end)))

countdown = lain.widgets.contrib.countdown({
    promptbox = mypromptbox,
    settings = function()
        if remaining >= 0 then
            widget:set_text(" " .. remaining)
        elseif remaining <= 0 and remaining >= -60 then
            widget:set_text(" " .. remaining)
            if remaining % 2 == 1 then
                countdown_icon:set_image(countdown_normal)
                widget:set_text(" Time is up")
            else
                countdown_icon:set_image(countdown_up)
                widget:set_markup(markup(waring," Time is up"))
            end
        else
            widget:set_text("")
            countdown_icon:set_image(countdown_normal)
        end
    end
})
```
