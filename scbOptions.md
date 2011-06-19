Every plugin that's more than 100 lines of code has at least one setting stored in the database. The functions that come with WordPress for managing options are ok, but they can be used better.

Here's how the scbOptions class makes your life easier as a plugin developer:

<h3>Advantages</h3>
<h4>All in one place</h4>
scbOptions stores all fields in a single database row. Ask any WP plugin author worth his salt and he will agree that that's the way to go.
<h4>Clean up on your way out</h4>
When the plugin is uninstalled, the options will also be deleted to keep the database clean.

<!--more-->

<h3>Usage</h3>
<h4>Creating a set of options</h4>
<pre lang="php">$defaults = array(
	'color' => 'orange',
	'size' => 'large',
	'version' => '1.5'
);
$options = new scbOptions('pumpkin_settings', __FILE__, $defaults);
</pre>
The first argument is the option name.

The second arg. is a reference to the <em>main plugin file</em>.

The third argument is an array with default values (optional).
<h4>Accessing fields</h4>
<pre lang="php">// Get a single setting
$options->color;
// Result: 'orange'

// Get a single setting (traditional)
$options->get('color');
// Result: 'orange'

// Get a selection of fields
$options->get(array('color', 'size'));
// Result: array([color] => orange, [size] => large)

// Get all fields
$options->get();
// Result: Array([color] => orange, [size] => large, [version] => 1.5)
</pre>
<h4>Modifying fields</h4>
<pre lang="php">// Modify a single setting
$options->color = 'blue';

// Modify a single setting (traditional)
$options->set('color', 'blue');

// Modify one or more fields
$options->set(array(
	'color' => 'blue',
	'size' => 'medium'
));

// Reset all fields to default values
$options->reset();
</pre>