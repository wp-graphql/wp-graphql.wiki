## Example Queries
Here's some example queries to get you going with experimenting. You can simply copy and paste these into the GraphiQL 
query inspector and you'll receive a response of data in the same shape as the request. There's also a video walkthrough 
of GraphQL queries using WPGraphQL here: 
<a href="https://www.wpgraphql.com/2017/02/17/intro-to-wpgraphql-queries/">https://www.wpgraphql.com/2017/02/17/intro-to-wpgraphql-queries/</a>

#### Get a list of posts:
```
{
    posts{
        edges{
            node{
                id
                title
                link
                slug
                date
            }
        }
    }
}
```

#### Get a list of category terms:
```
{
  categories{
    edges{
      node{
        id
        name
        link
        slug
      }
    }
  }
}
```

#### Get a list of posts, with the categories it's attached to:


```
{
  posts {
    edges {
      node {
        id
        title
        link
        slug
        date
        categories {
          edges {
            node {
              id
              link
              slug
            }
          }
        }
      }
    }
  }
}

```
