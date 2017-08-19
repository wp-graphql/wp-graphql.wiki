### Add Custom Field to Root Schema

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

### Expose Custom Post Type for GraphQL Query

When adding a Custom Post Type, 3 attributes are used to expose the Object to `wp-graphql`.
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