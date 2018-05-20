## Context Module

Context module is the top level module of the context layer. This layer usually only exposed CRUD related functions for example `create_product` or `update_order`. Web layers can only invoke functions in this layer.

Function in the context module usually just does 4 things:

- Use the corresponding policy module to authorize the request
- Make the appropriate function calls to service module
- Translate the data returned from service functions
- Construct a response using the data

The default context function implementation is in `BlueJet.Context.Default`, most contexts use these default implementations so the actual code for the context module is very minimum.

## Policy Module



## Service Module

## Data Module

## Proxy Module

## Query Module