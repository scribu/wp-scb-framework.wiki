`html()` is a function you can use for generating HTML.

Note that the attributes are passed through `esc_attr()`, but _the content is not escaped_ in any way.

### Basic
* Input:  `html( 'p', 'Hello world!' );`
* Output: `<p>Hello world!</p>`

### Attributes
* Input:  `html( 'a', array( 'href' => 'http://example.com' ), 'A link' );`
* Output: `<a href="http://example.com">A link</a>`

### Self-closing tags
* Input:  `html( 'img', array( 'src' => 'http://example.com/f.jpg' ) );`
* Output: `<img src="http://example.com/f.jpg" />`

### Multiple arguments as content

Input:

```
html( 'ul',
  html( 'li', 'a' ),
  html( 'li', 'b' )
);
```

Output: `<ul><li>a</li><li>b</li></ul>`
