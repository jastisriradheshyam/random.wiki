```
conky.config = {
	alignment = 'top_left',
	background = false,
	draw_borders = false,
	draw_outline = false,
	draw_shades = false,

	double_buffer = true,

	own_window = true,
	own_window_class = 'Conky',
	own_window_type = 'desktop',
	
	own_window_transparent = true,
	own_window_argb_visual = true,
	own_window_argb_value = 0,
	
	out_to_console = false,
	out_to_ncurses = false,
	out_to_stderr = false,
	out_to_x = true,
	
	use_spacer = 'none',

	use_xft = true,
}

conky.text = [[
]]
```

---
## Links
- [Configuration Settings](http://conky.sourceforge.net/config_settings.html)
- [Window Configuration · brndnmtthws/conky Wiki](https://github.com/brndnmtthws/conky/wiki/Window-Configuration)
    - contanes about `own_window_argb_value`, `own_window_transparent`, `own_window_argb_visual`