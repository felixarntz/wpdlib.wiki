* **Class:** [`WPDLib\Components\Menu`](https://github.com/felixarntz/wpdlib/blob/master/inc/WPDLib/Components/Menu.php)
* **Slug must be:** unique among all menu instances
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

## Notes

Every component that can be a child of this component should incorporate two methods:
* `add_to_menu()` should accept an `$args` array containing the fields `mode` (either 'menu' or 'submenu'), `menu_label`, `menu_icon` and `menu_position`; the function should then call `add_menu_page()` or `add_submenu_page()` (depending on the `mode` field) appropriately and return the label that the submenu item (i.e. what the component represents) should have
* `get_menu_slug()` _(optional)_ should return the menu slug of the component instance; if not provided, the component slug will be considered the menu slug

A tiny hint: You can provide an empty menu slug if you want to create admin pages that are not part of any menu.