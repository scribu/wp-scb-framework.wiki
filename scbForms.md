scbForms is a class that simplifies form generation.

Why you should use it:

* automatically handles escaping; no need to worry about XSS attacks anymore
* given formdata, it finds the appropriate value and sets checked/selected attributes
* wraps checkboxes and radio buttons in &lt;label> tags so they're easier to click

<h3>input($args, $formdata = array())</h3>

This is the main method, with which you can generate one or more form elements of the same type,	including &lt;select&gt;s and &lt;textarea&gt;s.

$args is an associative array of arguments that define what form element should be generated.

General args:

<ul>
	<li><em>type</em> - string  (mandatory)</li>
	<li><em>name</em> - string | array  (mandatory)</li>
	<li><em>value</em> - string | array</li>
	<li><em>desc</em> - string | array | bool</li>
	<li><em>desc_pos</em> - 'before' | 'after' | 'foo %input% bar'  (default: after)</li>
	<li><em>extra</em> - string | array Extra HTML attributes like class, style etc.</li>
</ul>

'checkbox' specific arguments:

<ul>
	<li><em>choices</em> - array(value => label) | The possible values</li>
	<li><em>checked</em> - bool | string  Force the checkbox button to be checked or not</li>
</ul>

'radio' and 'select' specific arguments:

<ul>
	<li><em>text</em> - bool | string  By default, an empty option is generated. This can be disabled by setting the text argument to <em>false</em></li>
	<li><em>choices</em> - array(value => label) | The possible values</li>
	<li><em>numeric</em> - bool (default: false)  If set to false, the method will attempt to convert a numeric choices array to an associative one</li>
	<li><em>selected</em> - string  Force a certain option to be selected</li>
</ul>

$formdata is also an associative array with the data with which to pre-fill the elements.

<h3>Examples</h3>

<strong>Simple text input:</strong>

<pre lang="php">
scbForms::input(array(
	'type' => 'text',
	'name' => 'title',
	'value' => 'Insert title here',
));
</pre>

The input will be prefilled with the text 'Insert title here'.

<strong>Multiple radio buttons:</strong>
<pre lang="php">
$data = array( 'size' => 'medium' );

scbForms::input(array(
	'type' => 'radio',
	'name' => 'size',
	'choices' => array('small', 'medium', 'large')
), $data);
</pre>

This will generate three radio buttons, with the middle one selected.


<strong>A dropdown element:</strong>
<pre lang="php">
$data = array( 'language' => 'en' );

scbForms::input(array(
	'type' => 'select',
	'name' => 'language',
	'choices' => array( 'en' => 'English', 'fr' => 'French', 'de' => 'German' )
), $data);
</pre>

This will generate a &lt;select&gt; element with 3 options. The selected one will be 'en'.

More examples can be found here:

http://plugins.trac.wordpress.org/browser/scb-framework/trunk/example.php