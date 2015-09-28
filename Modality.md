xRadar is a "modal" radar client, which means that there isn't a single key configuration, but rather several "modes" in which the same key might do different things.

## Motivation

Inspired by the [Vim](http://www.vim.org/) text editor, being modal means there is more room for keybindings
(since the same key can be used for multiple things depending on the mode), which
means less typing and less use of the mouse. Furthermore, since you are not, by default, sitting in a text-input
box, there's no need to require awkward key-chording (such as `<ctrl-f>`) to get anything done.
This, in turn, makes it faster and easier to get things done.

## The Modes

### Normal Mode

This is the mode you will spend your most time in, and has the most built-in mappings. From normal mode you can access the other modes, adjust the view, toggle various info windows, select aircraft, and so on.

### Flight Strip Mode

This mode lets you view and manage flight strips. Whereas in normal mode the hjkl keys will move your view
left, down, up, and right, respectively, in Flight Strip mode, the keys will move your cursor across available
flight strips in those directions. By holding shift while pressing those keys (IE: HJKL), you can rearrange the
position of the strips. 

### Insert Mode

You may also think of this as "chat" mode, as that is its primary purpose. Pressing `i` from normal mode will open
a text input box whose contents will get sent to the primary frequency, prefixed with the selected Aircraft's callsign,
if any. Unlike other radar clients, you cannot input commands like `.atis <callsign>` in Insert mode (see Command 
Mode below).
However, xRadar does have a powerful alias expansion system which is compatible with VRC-style aliases. Typing a
space after the alias name (eg, `.afd `) will immediately expand the alias so you can see what you're doing. Any
positional variables (such as `$1`) can be jumped between using the `<tab>` key; the first one, if any, will be
selected automatically, so you can just start typing.

Press `<enter>` to submit the contents of the box, and `<esc>` to cancel. 

If you have filtered that chat into a 1-on-1 chat, pressing `i` will act as a private reply, instead of an on-frequency broadcast.

### Command Mode

As its name suggests, Command Mode lets you directly enter commands, without needing a prefix like `.`. It is
entered, by default, by hitting `:` (that's the semi-colon key while pressing shift). Any command
you see with a text binding may be entered the same way in command mode, with the outer parentheses optional. 
For example, you may request the ATIS for the controller `NY_CTR` by typing `atis ny_ctr` in the Command Mode box.

While different from Insert Mode functionally, Command mode is built on top of it, so things like alias expansion will also work in command mode.