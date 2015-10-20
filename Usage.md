A specific goal was to make usage of the _Definitely_ plugins as simple as possible. It should be so simple that even someone who has just started developing things should be able to manage it.

The only things you need to know to work with any of the plugins is:
* how to hook into a WordPress action
* how to call a single class function
* how to handle an array

For all of the plugins, the steps you need to perform as a developer are the same: You hook into the plugin's initialization action. The hooked-in function will receive the plugin's main class as a parameter. You call the `add_components()` method of this class and specify a (probably huge) array of all the components and their data as the first parameter and a scope name (any unique identifier for your plugin, theme or whatever you are creating the components for) as the second parameter.

**Example:**
Let's say there would be a _Definitely_ plugin which contains three components: `Foo`, `Bar` (subtype of `Foo`) and `Foobar` (subtype of `Bar`). Let's imagine each of the components would have the properties 'title', 'description' and 'position', and in addition, `Bar` would have 'size' and `Foobar` would have 'type'. And finally, let's say the initialization action of the plugin would be called `wpfb`.

Then the code you would need to write to add something could look like the following:
```php
    function myplugin_add_fb_components( $wpfb ) {
        $wpfb->add_components( array(
            'my-custom-foo'        => array(
                'title'                => 'My Custom Foo',
                'description'          => 'This is a custom Foo instance.',
                'bars'                 => array(
                    'my-custom-bar'        => array(
                        'title'                => 'My Custom Bar',
                        'description'          => 'This is a custom Bar instance which is a child of My Custom Foo.',
                        'size'                 => 50,
                        'foobars'              => array(
                            'my-custom-foobar'     => array(
                                'title'                => 'My Custom Foobar',
                                'description'          => 'This is a custom Foobar instance which is a child of My Custom Bar.',
                                'type'                 => 'some-type',
                            ),
                            'my-other-foobar'      => array(
                                'title'                => 'My Other Foobar',
                                'description'          => 'This is a second custom Foobar instance which is a child of My Custom Bar.',
                                'type'                 => 'another-type',
                            ),
                        ),
                    ),
                ),
            ),
        ), 'myplugin' );
    }
    add_action( 'wpfb', 'myplugin_add_fb_components', 10, 1 );
```

Well, obviously the above plugin does not exist. :( But the above code should show you how all of them generally work. If not, you will also find a more specific documentation for each plugin itself in its own GitHub Wiki. There you will also find detailed information on all the available components for that plugin and which properties they support.