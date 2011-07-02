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
