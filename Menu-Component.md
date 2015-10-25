* **Class:** `WPDLib\Components\Menu`
* **Possible parents:** none
* **Possible children:** `WPOD\Components\Screen`, `WPPTD\Components\PostType`

This component represents a (top-level) menu item in the WordPress backend. It will automatically append all its children to the menu, making them submenu items.

## Properties

### `label`

* **Type:** _string_
* **Default:** 'Menu label'
* _(required)_

This will be the label of the top-level menu item.

### `icon`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This property defines the icon for the menu item. It can either be a image URL, a CSS class referring to a specific [dashicon](https://developer.wordpress.org/resource/dashicons/), an SVG image data string or 'none' which will replace the icon with an empty div that you can style. If it is an empty string the default gear dashicon will be used.

### `position`

* **Type:** _number_
* **Default:** _null_
* _(optional)_

A number that specifies the position of the menu item in the admin menu. For a list of positions of the WordPress Core menu items, please check out [this page](https://codex.wordpress.org/Function_Reference/add_menu_page) (you need to scroll down a bit).