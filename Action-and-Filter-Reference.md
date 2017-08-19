# Actions
## `graphql_init`
```php
/**
* Fire off init action
*
* @param WPGraphQL $instance The instance of the WPGraphQL class
*/
do_action( 'graphql_init', self::$instance );
```

## `graphql_root_query`
```php
/**
* Run an action when the RootQuery is being generated
*/
do_action( 'graphql_root_query' );
```

## `graphql_process_http_request`
```php
/**
* This action can be hooked to to enable various debug tools,
* such as enableValidation from the GraphQL Config.
*/
do_action( 'graphql_process_http_request' );
```

## `graphql_process_http_request_response`
```php
/**
* Run an action after the HTTP Response is ready to be sent back. This might be a good place for tools
* to hook in to track metrics, such as how long the process took from `graphql_process_http_request`
* to here, etc.
*
* @param $response array
* @param $graphql_results array
*/
do_action( 'graphql_process_http_request_response', $response, $graphql_results );
```

## `graphql_wp_object_type`
```php
/**
* Run an action when the WPObjectType is instantiating
*
* @param array $config Array of configuration options passed to the WPObjectType when instantiating a new type
* @param Object $this The instance of the WPObjectType class
*/
do_action( 'graphql_wp_object_type', $config, $this );
```

## `graphql_generate_schema`
```php
/**
* Fires before schema is generated, allowing for potential blacklisting/whitelisting.
* 
* @param $request string
* @param $operation_name string
* @param $variables string
* @param $app_context WPGraphQL\AppContext
*/
do_action( 'graphql_generate_schema', $request, $operation_name, $variables, $app_context );
```

## `do_graphql_request`
```php
/**
* Run an action as soon when do_graphql_request begins.
*
* @param string $request        The GraphQL request to be run
* @param string $operation_name The name of the operation
* @param string $variables      Variables to be passed to your GraphQL request
*/
do_action( 'do_graphql_request', $request, $operation_name, $variables );
```

## `graphql_execute`
```php
/**
* Run an action. This is a good place for debug tools to hook in to log things, etc.
*
* @since 0.0.4
*
* @param array      $result         The result of your GraphQL request
* @param            Schema          object $schema The schema object for the root request
* @param string     $operation_name The name of the operation
* @param string     $request        The request that GraphQL executed
* @param array|null $variables      Variables to passed to your GraphQL query
*/
do_action( 'graphql_execute', $result, $schema, $operation_name, $request, $variables );
```

## `graphql_post_object_mutation_update_additional_data`
```php
/**
* Run an action after the additional data has been updated. This is a great spot to hook into to
* update additional data related to postObjects, such as setting relationships, updating additional postmeta,
* or sending emails to Kevin. . .whatever you need to do with the postObject.
*
* @param int           $new_post_id      The ID of the postObject being mutated
* @param array         $input            The input for the mutation
* @param \WP_Post_Type $post_type_object The Post Type Object for the type of post being mutated
* @param string        $mutation_name    The name of the mutation (ex: create, update, delete)
*/
do_action( 'graphql_post_object_mutation_update_additional_data', $new_post_id, $input, $post_type_object, $mutation_name );
```

## `graphql_media_item_mutation_update_additional_data`
```php
/**
* Run an action after the additional data has been updated. This is a great spot to hook into to
* update additional data related to mediaItems, such as updating additional postmeta.
*
* @param int           $media_item_id    The ID of the mediaItem being mutated
* @param array         $input            The input for the mutation
* @param \WP_Post_Type $post_type_object The Post Type Object for the type of post being mutated
* @param string        $mutation_name    The name of the mutation (ex: create, update, delete)
*/
do_action( 'graphql_media_item_mutation_update_additional_data', $media_item_id, $input, $post_type_object, $mutation_name );
```

## `graphql_update_{$taxonomy->name}`
```php
/**
* Fires an action when a term is updated via a GraphQL Mutation
*
* @param int $term_id The ID of the term object that was mutated
* @param array $args The args used to update the term
* @param string $mutation_name The name of the mutation being performed (create, update, delete, etc)
*/
do_action( "graphql_update_{$taxonomy->name}", $existing_term->term_id, $args, $mutation_name );
```

## `graphql_insert_{$post_type_object->name}`
```php
/**
* Fires after a single term is created or updated via a GraphQL mutation
*
* The dynamic portion of the hook name, `$taxonomy->name` refers to the taxonomy of the term being mutated
*
* @param int    $post_id       Inserted post ID
* @param array  $args          The args used to insert the term
* @param string $mutation_name The name of the mutation being performed
*/
do_action( "graphql_insert_{$post_type_object->name}", $post_id, $post_args, $mutation_name );
```

