> [!WARNING]
> **This wiki page is not valid anymore beginning from 0.3.14-beta09 and newer**

This wiki page is a guide on how to use the new Theme Editor introduced with v0.3.3. As the Theme Editor provides a lot of features and you are basically editing the Theme file directly (but still via an UI), this guide aims to assist you in understanding how to work with all the features.

# Structure of Themes

Themes in FlorisBoard consist of grouped-together attributes. Each attribute contains a theme value, which can be a reference to another value, a solid color, a switch (on or off) or a raw text. The Theme supports any given combination of groups/attributes, but FlorisBoard expects certain attributes to be present to function properly.

The following is a list of all groups and attributes FlorisBoard expects and explains their use. If you create a new Theme from either `Floris Day/Night` or `Floris Day/Night Borderless`, most of this will be properly pre-configured and you will only have to make small changes according to your liking.

## Group `window`

This group contains all related colors which are used across the window and which affect the Android navigation bar.

- `colorPrimary`: The primary color which will be used (at least by default) to color the enter key and to color the active tab indicator in the media input view.
- `colorPrimaryDark`: A dark variant of the primary color. Currently no real use in the project, but a default color in the Android ecosystem.
- `colorAccent` The accent color which will be used to color the active tab indicator of the emoji keyboard.
- `navigationBarColor`: The color of the Android navigation bar.
- `navigationBarLight` The text color of the Android navigation bar. Can only be `true` for white text and `false` for black text. This is a limitation of the Android system, as it only allows for a Boolean to be set.
- `semiTransparentColor` A color shade used to overlay some buttons when they are pressed.
- `textColor` The default text color within the keyboard. Unless otherwise configured, all keys and the Smartbar reference and use this color for text.

## Group `keyboard`

This group contains all attributes related to the keyboard background. At the time of writing this guide (v0.3.3), this group only lets you configure the background of the keyboard. For configuring the theme of keys, go to the `key` group below.

- `background`: The background color of the keyboard.

## Group `key`

This group contains the theme for a key and allows for many sub-groups (denoted with a colon `:`). The base group `key` without a colon allows you to define the base theme for a key, which will be used by all keys unless overridden by a sub-key group.

### Supported attributes

- `background`: The background color of the key (Can be fully transparent for "borderless" themes)
- `backgroundPressed`: The background color when the touch input pointer touches the key
- `foreground`: The text color of the key
- `foregroundPressed`: The text color of the key when pressed
- `showBorder`: If the key should have a border around or not. Best use to set it to true if you have a non-transparent key background and to false for fully transparent key backgrounds.

### Sub-grouping the `key` class

NOTE: In v0.3.3 only, the group name input won't accept colons. This prevents you from creating new groups within the UI. v0.3.4 will fix this.

You can add specific themes for every key by adding another key group with special modifiers attached. The sub-group allows for the same attributes as the `key`, although if you only want to override a specific attribute (e.g. `foreground`), FlorisBoard will fetch the other attributes from the base key style. The base syntax for the sub group name is as follows:

- `key:<label_of_key>:<caps_modifier>` - Using both a label and a caps modifier
- `key::<caps_modifier>` - Using only a caps modifier
- `key:<label_of_key>` - Using only a label

#### `<label_of_key>`

The label of the key is always the lowercase variant of the key. Special key's labels are as follows:

- `shift`: The shift key
- `delete`: The backspace / delete key
- `space`: The space bar
- `enter`: The enter key
- `view_symbols`: The switch to symbol key in the bottom left corner
- `language_switch`: The language switch key
- `switch_to_media_context`: The emoji button

#### `<caps_modifier>`

- `caps`: Applies a custom style only if the current keyboard state is in caps (does not trigger for caps-lock!!)
- `capslock`: Applies a custom style only if the current keyboard state is in caps-lock (does not trigger for caps!!)

## Group `media`

This group defines all colors important for the media input view.

- `foreground`: The text color of all text in the media input
- `foregroundAlt`: The alternate text color in the media input view

## Group `oneHanded`

This group defines all keys for the one-handed UI.

- `background`: The background color of the one-handed side strip
- `foreground`: The text color of the buttons in the one-handed side strip

## Group `popup`

- `background`: The background color of a popup
- `backgroundActive`: The background color of an active accent/hint in the popup
- `foreground`: The text color of the accents/hints in the popup

## Group `privateMode`

This group defines all the colors for the private mode UI.

- `background`: The background color of the private mode
- `foreground`: The text color of the private mode

## Group `smartbar`

- `background`: The background color of the Smartbar
- `foreground`: The text color of the Smartbar
- `foregroundAlt`: The alternate text color of the Smartbar

## Group `smartbarButton`

- `background`: The background color of a Smartbar quick action button
- `foreground`: The text color of a Smartbar quick action button
