The plugin exposes all of the Core resources and fields, but you can append additional data to existing objects as well as expose Custom Post Types and Taxonomies.

### Add Custom Field to Core `WP_Post` Schema (i.e. Post Meta)

Four attributes are used to add a field
* A `slug` for the field (key in the `$fields` array)
* A `type` indicating data type
* A `description` for the auto-documenting functionality in `wp-graphql`
* A `resolve` containing a callable method (the current node object is available as the method parameter).

```php
add_action( 'graphql_root_queries', function( $fields ) {
	$fields['wordCampRocks'] = [
		'type' => \WPGraphQL\Types::string(),
		'description' => __( 'An example field showing how to add 
                                to the root schema', 'wp-graphql-publishers' ),
		'resolve' => function() {
			return 'Yes, it does';
		},
	];

	return $fields;
} );
```

### Add Custom Post Type for GraphQL Query

When adding a Custom Post Type, three attributes are used to expose the Object to `wp-graphql`.
* `show_in_graphql` - boolean
* `graphql_single_name` - string
* `graphql_plural_name` - string

```php
add_action( 'init', function() {
	register_post_type( 'book', [
		'label' => __( 'Books', 'wp-graphql-publishers' ),
		'supports' => [ 'title', 'editor', 'custom-fields' ],
		'public' => true,
		'show_in_graphql' => true,
		'graphql_single_name' => 'book',
		'graphql_plural_name' => 'books',
	] );
} );
```

### Add Custom Taxonomy
```php
add_action( 'init', function() {
	register_taxonomy( 'genre', 'book', [
		'label' => __( 'Genre' ),
		'public' => true,
		'show_in_graphql' => true,
		'graphql_single_name' => 'genre',
		'graphql_plural_name' => 'genres',
		'hierarchical' => true,
	]);
} );
```