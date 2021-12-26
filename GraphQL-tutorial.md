# Introduce
GraphQL:
- A query language for APIs.
- An open-source server-side technology that was developed by Facebook to optimize RESTful API calls.

Why GraphQL

# GraphQL - JavaScript
## graphql

### Query Type

```javascript
const WordType = new GraphQLObjectType({
    name: 'wordType',
    fields: () => ({
        word: { type: GraphQLString },
        meaning: { type: GraphQLString },
    })
});
```

### Schema

```javascript
var schema = new GraphQLSchema({
    query: new GraphQLObjectType({
        name: 'RootQueryType',
        fields: {
            hello: {
                type: new GraphQLList(WordType),
                resolve() {
                    return FakeDatabase.PHRASAL_VERB_DATA;
                },
            },
        },
    }),
});
```

## express-graphql

```javascript
import { graphqlHTTP } from 'express-graphql';

app.use('/graphql', graphqlHTTP({
    schema: schema,
    graphiql: true,
}));
```