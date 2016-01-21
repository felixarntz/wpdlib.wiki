This page contains the documentation on all the available field types in _WPDLib_. You probably came here since you're using one of the _Definitely_ plugins and are looking for information about the properties you can assign to a field component there.

The difference between a field component in a _Definitely_ plugin and the field types below is that each field component basically contains an instance of one of the below field types to handle its data, depending on which type you specify in the field component's `type` property. That is because field components between several plugins may differ in how they store and load their data and which functionality they provide - while the actual field controls and their validation mechanisms work exactly the same everywhere. The latter is where the below field types come into play.

Note that field components in a _Definitely_ plugin may support additional properties (such as `title`, `type`, `default`, ...), not only those below. Those additional properties depend on the plugin you're using and are documented in that plugin's Field Component Reference.

## Available Field Types

The field type of the field must be specified as the `type` property of the field component. The following field types are available:

* ['text'](#general-properties)
* ['tel'](#general-properties)
* ['email'](#general-properties)
* ['url'](#general-properties)
* ['color'](#general-properties)
* ['checkbox'](#checkbox-properties)
* ['select'](#selectable-properties) (also supports posts / terms / users listings)
* ['multiselect'](#selectable-properties) (also supports posts / terms / users listings)
* ['radio'](#selectable-properties) (also supports posts / terms / users listings)
* ['multibox'](#selectable-properties) (also supports posts / terms / users listings)
* ['number'](#number-properties)
* ['range'](#number-properties)
* ['datetime'](#date-and-time-properties)
* ['date'](#date-and-time-properties)
* ['time'](#date-and-time-properties)
* ['textarea'](#textarea-properties)
* ['wysiwyg'](#textarea-properties)
* ['media'](#media-properties)
* ['map'](#map-properties)
* ['repeatable'](#repeatable-pxaroperties)

## Field Properties

Here you find information on all the properties you can provide for the different field types. Note that most field types share some of their properties with other field types so those are grouped accordingly. The properties in the [General Properties section](#general-properties) are supported by all field types while the other sections provide insight on the properties which only apply to some specific field types. Note that all fields support any property prefixed with `data-`. They are not handled by _WPDLib_, you should just be aware that you are allowed to use them in case you wanna do something with them.

### General Properties

The following properties are supported by (almost) all field types. However, except for the `placeholder` and `required` properties, you will probably rarely use those since they are not relevant for the most part.

Note that the color field type won't render as the default HTML5 field, but instead it will use the JavaScript WP Color Picker bundled in WordPress.

#### `id`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

The ID attribute of the input field. This property is actually required, but it is managed automatically by the _Definitely_ plugins, so you should not specify it manually. If the field type contains multiple inputs (such as a 'radio' for example), the ID is suffixed to make each input's ID unique.

#### `name`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

The name attribute of the input field. This property is actually required, but it is managed automatically by the _Definitely_ plugins, so you should not specify it manually. If the field type's value is an array (for example in a 'multiselect' field), the name is suffixed appropriately.

#### `class`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

The class attribute of the input field (you can add multiple classes delimited by a space). In general the attribute is added to the actual input field, but if the field type contains multiple input fields, the class will be applied to the wrapper so that every part of the field type can be specifically tweaked via CSS. It is recommended not to rely on one of these class names when using JavaScript.

#### `placeholder`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This placeholder (if provided) will be used as the placeholder attribute of the input (if applicable) or as the first dropdown option in 'select' and 'multiselect' fields.

#### `required`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

Depending on the value, the 'required' attribute is added to the input field. More importantly though, it affects the actual validation, resulting in an error if no value is provided in a required field. The _Definitely_ plugins handle that behavior.

#### `readonly`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

Depending on the value, the 'readonly' attribute is added to the input field.

#### `disabled`

* **Type:** _boolean_
* **Default:** _false_
* _(optional)_

Depending on the value, the 'disabled' attribute is added to the input field.

### Checkbox Properties

The checkbox value is always stored as a _boolean_ value referring to whether the checkbox is currently checked or unchecked. It supports one additional property:

#### `label`

* **Type:** _string_
* **Default:** 'Enable?'
* _(optional)_

This label will be shown beside the actual checkbox. You should always define it to provide a more useful text than just `Enable?`.

### Selectable Properties

The following properties apply to the field types 'select' (dropdown where you can select a single option), 'multiselect' (dropdown where you can select multiple options), 'radio' (group of radio buttons where you can select a single option) and 'multibox' (group of checkboxes where you can select multiple options).

#### `options`

* **Type:** _array_
* **Default:** _empty array_
* _(required)_

This array should contain the available options, generally in `$value => $label` format. However you have some advanced possibilities here as well: For example you can also provide images or colored boxes instead of plain labels. To do this, you need to specify an array for the label, containing either an 'image' key with the image URL as value or a 'color' key with a hex color string as value. Note that in both cases you can also add a 'label' key to that array in order to show a label alongside the image / colorbox. The different possibilities you have here can be used interchangeably (although you probably shouldn't do it in a single field because it might look a little weird if some options have images while others don't.

There is another special way in which you can use the `options` property: You can get a list of specific WordPress content. If you need to achieve this, the property must contain only one element:

* use `array( 'posts' => $post_type_name )` to get a list of `$post_ID => $post_title` (specify an empty string/array or 'any' to get posts of any post type)
* use `array( 'terms' => $taxonomy_name )` to get a list of `$term_ID => $term_name` (specify an empty string/array or 'any' to get terms of any taxonomy)
* use `array( 'users' => $user_role )` to get a list of `$user_ID => $user_display_name` (specify an empty string or 'any' to get users of any role)

While you can use the above array formats on any of the selectable field types, it's recommended to only use them on 'select' on 'multiselect' since those are dropdowns. Content lists can be very long, so they might fill up your entire admin page if you're using 'radio' or 'multibox'.

### Number Properties

The following properties apply to the field types 'number' and 'range'. Note that the 'range' field type will be displayed as a range with a number input beside it (since only seeing the bar without any idea of the number it is currently set to is pretty bad for UX).

#### `step`

* **Type:** _integer|float_
* **Default:** 1
* _(optional)_

This value will be added to the input field as the step attribute. More importantly, this value will determine whether the stored field value should be an _integer_ or a _float_.

#### `min`

* **Type:** _integer|float_
* **Default: _empty string_
* _(optional)_

If provided, the min attribute will be added to the input field. More importantly, its value will also be used for validation.

#### `max`

* **Type:** _integer|float_
* **Default:** _empty string_
* _(optional)_

If provided, the max attribute will be added to the input field. More importantly, its value will also be used for validation.

### Date and Time Properties

The following properties apply to the field types 'datetime', 'date' and 'time'. These field types are rendered as datetime / date / time pickers (according to the type). Although their values are printed in a formatted fashion in the input fields, the values are stored as a numeric string in the format 'YmdHis' (for 'datetime'), 'Ymd' (for date) or 'His' (for 'time'). This allows to compare them in a numeric way. Be sure to **always** remember that, although they are in numeric format, they are not timestamps. You need to transform them using PHP's `strtotime()` as usual.

#### `min`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This value must be a formatted date in the format 'YmdHis' (for type 'datetime'), 'Ymd' (for type 'date') or 'His' (for type 'time') respectively. If provided, it is used for validating that the field value is always greater than this value.

#### `max`

* **Type:** _string_
* **Default:** _empty string_
* _(optional)_

This value must be a formatted date in the format 'YmdHis' (for type 'datetime'), 'Ymd' (for type 'date') or 'His' (for type 'time') respectively. If provided, it is used for validating that the field value is always lower than this value.

### Textarea Properties

The following property is supported by the field types 'textarea' and 'wysiwyg'. The difference between the two field types is that 'wysiwyg' uses the default WordPress editor while 'textarea' is just a plain textarea.

#### `rows`

* **Type:** _integer_
* **Default:** 5
* _(optional)_

This value specifies the number of rows the input field should have.

### Media Properties

The following properties apply to the field type 'media'. This field type is rendered using a custom jQuery plugin WP Media Picker which was created specifically to handle the WordPress Media Uploader in custom fields.

#### `store`

* **Type:** _string_
* **Default:** 'id'
* _(optional)_

This property defines whether the field should store the attachment ID or the attachment url of the attachment selected. Specify either 'id' or 'url' here.

#### `mime_types`

* **Type:** _string|array_
* **Default:** 'all'
* _(optional)_

This property specifies the valid file MIME types for the field. You can either specify a single MIME type as a string or multiple inside an array. You're also free to choose whether you want to specify a full MIME type (for example 'image/jpeg'), a toplevel MIME type (for example 'image'), a file extension (for example 'jpg') or one of WordPress' internal media types (almost similar to toplevel MIME types, but it is a little more distinguished; look at the source code of [`wp_ext2type()`](https://developer.wordpress.org/reference/functions/wp_ext2type/) for a list of available types). All those ways of limiting allowed files can be used in an array too, you may also combine them if you need (although in most cases you probably don't).

### Map Properties

The following property applies to the field type 'map'. This field type is rendered using a custom jQuery plugin WP Map Picker which was created specifically to handle map fields with location picker in custom fields.

#### `store`

* **Type:** _string_
* **Default:** 'address'
* _(optional)_

This property defines whether the field should store the address or the geo-coordinates (latitude and longitude) of the location selected. Specify either 'address' or 'coords' here. In case you store coordinates, be aware that both latitude and longitude are stored in a single field, separated by a '|'.

### Repeatable Properties

A repeatable field is a special type of field. It's not an actual field itself, instead it bundles multiple fields together in a group. The user can then add or remove instances of these groups of fields dynamically. This can be useful for example if you were to create settings for an image gallery where the user could define an undefined number of images alongside with captions - or in dozens of other use-cases. As far as the UI goes, every group is displayed as a row in a table where each column represents one of the internal fields.

Since a repeatable field contains multiple other fields, you need to specify these fields inside the repeatable field's definition - you can also specify a maximum limit of how many groups can be added. In particular, you must use the `repeatable` property.

#### `repeatable`

* **Type:** _array_
* **Default:** _empty array_
* _(required)_

This array must contain a key `fields` which has an array of fields as value. Each field must have the slug as key and the properties as value, just like when defining standard fields. The available properties are just the same like for all the above fields, and you obviously need to specify a `type` key what field type the field should have. You also need to define a `title` key which should contain the title / label for the field. This will be used as the header of the field's column in the repeatable table. All above field types are supported except for the following:

* 'wysiwyg' (not supported)
* 'textarea', 'radio' and 'multibox' (will be transformed into a 'text', 'select' or 'multiselect' with equal properties, respectively)
* and obviously, 'repeatable' is not supprted either (you can't nest them)

The `repeatable` array can optionally contain a `limit` key which must be an integer that defines the maximum amount of repeatable groups in this field. If it is set to 0 (default), the amount is unlimited.