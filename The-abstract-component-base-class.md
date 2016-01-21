The abstract class `WPDLib\Components\Base` is the superclass that every component must be derived from. All the components in any of the _Definitely_ plugins are subclasses of it, and if you're considering to use _WPDLib_ for a plugin of your own, make sure to stick to that convention.

The class includes functionality related to adding children, retrieving component data and validating the component.

The following is the class reference for the abstract class `WPDLib\Components\Base`.

## Properties

Note that, although all properties are _protected_, they can still be accessed publicly through the magic `__get()` function. This also applies to all properties stored inside the `$args` array - they can be publicly accessed as if they were members of the class.

### `$slug`

* **Type:** _string_
* **Default:** _empty string_
* **Access:** _protected_

Holds the slug of the component.

### `$args`

* **Type:** _array_
* **Default:** _empty array_
* **Access:** _protected_

Holds the properties of the component.

### `$scope`

* **Type:** _string_
* **Default:** _empty string_
* **Access:** _protected_

Holds the scope the component belongs to.

### `$parents`

* **Type:** _array_
* **Default:** _empty array_
* **Access:** _protected_

Holds the component's parent components (in most cases it will be just one), separated by class name.

### `$children`

* **Type:** _array_
* **Default:** _empty array_
* **Access:** _protected_

Holds the component's child components, separated by class name.

### `$validated`

* **Type:** _bool_
* **Default:** _false_
* **Access:** _protected_

Stores whether the component has been validated yet.

### `$valid_slug`

* **Type:** _bool|null_
* **Default:** _null_
* **Access:** _protected_

Stores whether the component slug is valid (if it has already been validated).

### `$validate_filter`

* **Type:** _string_
* **Default:** _empty string_
* **Access:** _protected_

Holds the name of the filter that should be executed once the component has been validated.

## Methods

### `__construct( $slug, $args )`

* **Access:** _public_
* **Parameters:**
    * _string_ `$slug`: the slug of the component
    * _array_ `$args`: an array of properties for the component

The constructor sets the component slug and properties.

### `__set( $property, $value )`

* **Access:** _public_
* **Parameters:**
    * _string_ `$property`: property to set a value for (either a class member or a property in the `$args` member)
    * _mixed_ `$value`: value to set this property to

This magic methods provides public write access to all class members and also to all properties in the `$args` array. Note that writing any parameters at runtime is discouraged as it may lead to unexpected behavior. In particular, you should never be in need to adjust class members (_WPDLib_ already takes care of those) - only properties in `$args`, if at all. You can only write properties before the WordPress `init` hook.

### `__get( $property )`

* **Access:** _public_
* **Parameters:**
    * _string_ `$property`: property to get its value (either a class member or a property in the `$args` member)
* **Return Value:** _mixed|null_: the value of the property or null if the property does not exist

This magic method provides public read access to all class members and also to all properties in the `$args` array. You will mostly only use it to access `$slug` and properties in `$args`. While you can also access `$parents` and `$children` this way, it is recommended to use the equivalent functions for those instead (see further below).

### `__isset( $property )`

* **Access:** _public_
* **Parameters:**
    * _string_ `$property`: property to check whether it is available
* **Return Value:** _bool_: _true_ if the property is available, _false_ otherwise

This magic method provides provides a way to check whether a property exists in the class.

### `add( $component )`

* **Access:** _public_
* **Parameters:**
    * _WPDLib\Components\Base_ `$component`: a component to add as a child for this component
* **Return Value:** _WPDLib\Components\Base|WPDLib\Util\Error_: either the component added or an error object

This method adds another component as a child for this component. The function will perform multiple checks whether the component to add is a valid child for the current component. It will furthermore validate the new component's properties and then add it as a child if everything was successful. This function must be called before the WordPress `init` hook.

### `get_path()`

* **Access:** _public_
* **Return Value:** _string_ the slug path to the component

This method returns the path to the component which you can use to access the component in `WPDLib\Components\Manager::get()`. A such path consists of the component slugs leading to this component, each separated by a dot.

### `get_class_path()`

* **Access:** _public_
* **Return Value:** _string_ the slug path to the component

This method returns the class path to the component class which you can use in combination with the path returned by `get_path()` to access the component in `WPDLib\Components\Manager::get()`. A such path consists of the class names leading to this component class, each separated by a dot.

### `get_children( $class = '' )`

* **Access:** _public_
* **Parameters:**
    * _string_ `$class` _(optional)_: a class name to only return children of that class
* **Return Value:** _array_: an array of child components

This method returns the children of the component. By default it will return all children. If a specific class name is provided, it will only return children of that class.

### `get_parent( $index = 0, $depth = 1)`

* **Access:** _public_
* **Parameters:**
    * _integer_ `$index` _(optional)_: an integer to specify the index of the parent (only valid if class can have multiple parents)
    * _integer_ `$depth` _(optional)_: an integer to specify the depth of the parent to return (for example 2 to return the grandparent component)
* **Return Value:** _WPDLib\Components\Base|null_: the parent component or null if it does not exist

This method returns the parent of this component. For most components, the function can easily be called without any parameters since most components only allow one parent anyways.

### `validate( $parent = null )`

* **Access:** _public_
* **Parameters:**
    * _WPDLib\Components\Base|null_ `$parent` _(optional)_: the parent component for this component
* **Return Value:** _bool|WPDLib\Util\Error_: _true_ if the component has been validated, _false_ if it already has been validated before or an error object if an error occurred during the validation

This method validates the component. Although it is public, it should not be used - it is called by _WPDLib_ itself when the component is added (either to another component or as a toplevel component).

### `is_valid_slug( $parent = null )`

* **Access:** _public_
* **Parameters:**
    * _WPDLib\Components\Base|null_ `$parent` _(optional)_: the parent component for this component
* **Return Value:** _bool_: true if the component slug is valid, false otherwise

This method checks whether the component slug is valid.

### `get_defaults()`

* **(abstract)**
* **Access:** _protected_
* **Return Value:** _array_: the array of default values for each property

This method returns the default values for all properties in the `$args` member.

### `supports_multiparents()`

* **(abstract)**
* **Access:** _protected_
* **Return Value:** _bool_: whether this component supports multiple parents

This method returns whether the component supports to have multiple parents. In most cases this should simply return _false_, but depending on what the component is needed for, there may be exceptions.

### `supports_globalslug()`

* **(abstract)**
* **Access:** _protected_
* **Return Value:** _bool|string_: whether this component supports global slugs

This method returns whether the component supports global slug. There are the following options: The function can either return _true_ to basically allow any slug, _false_ to ensure that the slug is a 100% unique or a class name of any parent component class to ensure that the slug is unique among all other components that are children of that component class.