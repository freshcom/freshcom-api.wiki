## Context Module

Context module is the top level module of the context layer. This module only contain CRUD related functions for example `create_product` or `update_order`. Web layers can only invoke functions in this module.

Function in the context module usually just does 4 things:

- Use the corresponding policy module to authorize the request
- Make the appropriate function calls to service module
- Translate the data returned from service functions
- Construct a response using the data

The default context function implementation is in `BlueJet.Context.Default`, most contexts use these default implementations so the actual code for the context module is very minimum.

## Policy Module

Policy modules contain authorization related functions, each context module should have its own associated policy module for authorizing each context functions. Policy modules only expose 1 function which is the `authorize` function that usually just do the following 3 things:

- Get the role of the user that made the request
- Turns the request to a map of arguments for services if the user role is allowed
- Modify the arguments base on the user role

## Service Module

Service modules are the top layer module of the domain layer, it contain all domain level functions.

## Data Module

Data modules contains functions specifically for a data

## Proxy Module

Proxy modules are modules that contains functions used for access or modify data of other contexts, or to interact with third party services like S3 or Stripe.

## Query Module

