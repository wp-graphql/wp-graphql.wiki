## Developer Tools

GraphQL has a powerful IDE for composing queries called [GraphiQL](https://github.com/graphql/graphiql).

Check out the
* [WordPress plugin](https://github.com/wp-graphql/wp-graphiql)
* [Cross-platform Electron App](https://github.com/skevy/graphiql-app)

###### Install GraphiQL using Brew

```bash
brew cask install graphiql
```

#### In development

[wp-graphiql-desktop](https://github.com/wp-graphql/wp-graphiql-desktop)

### Documentation integrates into GraphiQL

As you register custom fields, post types and taxonomies with `wp-graphql`, the type indicators and descriptions are automatically ingested into GraphiQL as you compose queries.


## Extensions and/or plugins with WPGraphQL support
There are a few extensions available as well:
- https://github.com/wp-graphql/wp-graphql-meta-query 
Adds support for meta_query
- https://github.com/wp-graphql/wp-graphql-tax-query
Adds support for tax_query
- https://github.com/roborourke/wp-graphql-meta
Adds support for automatically exposing fields registered using the `register_meta` API to GraphQL calls
- https://github.com/dfmedia/wp-term-timestamps
Simple plugin that stores created and modified timestamps along with the user ID as term_meta when terms are created and updated. Adds `created` and `modified` fields to TermObject's if this plugin is active alongside WPGraphQL.
