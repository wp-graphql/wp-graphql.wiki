# Actions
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

```php
/**
* This action can be hooked to to enable various debug tools,
* such as enableValidation from the GraphQL Config.
*/
do_action( 'graphql_process_http_request' );
```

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
