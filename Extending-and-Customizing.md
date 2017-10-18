The plugin exposes all of the Core resources and fields, but you can append additional data to existing objects as well as expose Custom Post Types and Taxonomies.

By default all custom objects are opt-in, similar to `show_in_rest` for the WP-API.

### Add Custom Field to Core `WP_Post` Schema (i.e. Post Meta)

Four attributes are used to add a field
* A `slug` for the field (key in the `$fields` array)
* A `type` indicating data type
* A `description` for the auto-documenting functionality in `wp-graphql`
* A `resolve` containing a callback (the current node object is available as the method parameter).

```php
add_action( 'graphql_root_queries', function( $fields ) {
	$fields['social_stats'] = [
		'type' => \WPGraphQL\Types::string(),
		'description' => __( 'A JSON string containing share counts from FB, Twitter, etc' ),
		'resolve' => function( \WP_Post $post ) {
			return get_post_meta( $post->id, 'social_stats', true );
		},
	];

	return $fields;
} );
```

##### Mutation Support (aka write support)

First add the field as described above and then:
1. Register input field with schema
1. Register a callback for writing data

```php
add_action( 'graphql_post_object_mutation_input_fields', function( $fields, \WP_Post_Type $post_type_object ) {
	if ( 'post' === $post_type_object->name ) {
		$fields['social_stats'] = [
			'type'        => \WPGraphQL\Types::string(),
			'description' => __( 'Mutation for writing social stats to database', 'wp-graphql-publishers' ),
		];
	}
	return $fields;
}, 10, 2 );
```

```php
add_action( 'graphql_post_object_mutation_update_additional_data', 'prefix_update_price', 10, 3 );

function prefix_update_price( $post_id, $input, \WP_Post_Type $post_type_object ) {
	if ( 'post' === $post_type_object->name && ! empty( $input['social_stats'] ) ) {
		update_post_meta( $post_id, 'social_stats', $input['social_stats'] );
	}
}
```

### Expose Custom Post Type or Custom Taxonomy to GraphQL Query

When adding a Custom Post Type, three attributes are used to expose the Object to `wp-graphql`.
* `show_in_graphql` - boolean
* `graphql_single_name` - string
* `graphql_plural_name` - string

##### Post Type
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

##### Taxonomy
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

### Add Capability Checks to Fields
```php
add_filter( 'graphql_root_queries', function( $fields ) {
	$defaultResolver = $fields['generalSettings']['resolve'];
	if ( current_user_can( 'eat_potato_chips' ) ) {
		$fields['generalSettings']['resolve'] = $defaultResolver;
	} else {
		$fields['generalSettings']['resolve'] = function() { throw new \Exception( 'You cannot do this brotato chip!' ); };
	}
	return $fields;
} );
```