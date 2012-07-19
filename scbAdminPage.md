Creates an administration page.

Minimal example:

```php
<?php

class Example_Admin_Page extends scbAdminPage {

	function setup() {
		$this->args = array(
			'page_title' => 'scb Example',
		);
	}

	function page_content() {
		echo html( 'p', 'Hello World!' );
	}
}
```

To instantiate the class, you would do something like this:

```php
<?php
function _scb_example_init() {
	if ( is_admin() ) {
		new Example_Admin_Page( __FILE__ );
	}
}
scb_init( '_scb_example_init' );
```

## Parameters

These are the parameters that scbAdminPage takes:
* **$page_title** _(string)_ (mandatory)
* **$parent** _(string)_  (default: options-general.php)
* **$capability** _(string)_  (default: 'manage_options')
* **$menu_title** _(string)_  (default: $page_title)
* **$page_slug** _(string)_  (default: sanitized $page_title)
* **$toplevel** _(string)_  If not empty, will create a new top level menu (for expected values see http://codex.wordpress.org/Administration_Menus#Using_add_submenu_page)
 * **$icon_url** _(string)_  URL to an icon for the top level menu
 * **$position** _(int)_  Position of the toplevel menu (caution!)
* **$screen_icon** _(string)_  The icon type to use in the screen header
* **$nonce string**  _(default: $page_slug)_
* **$action_link** _(string|bool)_  Text of the action link on the Plugins page (default: 'Settings')
* **$admin_action_priority** _(int)_  The priority that the admin_menu action should be executed at (default: 10)_