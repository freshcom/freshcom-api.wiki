On a high level, Freshcom API uses a 3 layer architecture, each layer consist of functions grouped in different type of modules.

![](https://user-images.githubusercontent.com/2549257/40343172-7181e34e-5d43-11e8-950e-db7428eb0c4d.png)

Some of these modules are concept from Phoenix Framework, others are specific modules defined in Freshcom to group related functions. The dependency of the layers is always downwards, for example application layer can call API functions in domain layer but can never call functions in the web layer. Also web layer cannot directly call functions in the domain layer.

The responsibility of the layers as follows:

- **Web Layer:** Responsible all HTTP related tasks including authentication.
- **Application Layer**: Responsible for authorizing the request and translating (i18n) the result returned from a service module function.
- **Domain Layer**: Responsible for all domain related logic and keeping all the data consistent.

## Micro-Application

Freshcom are built using smaller application we call micro-application, this is the same concept as what is widely known as micro-service, but because we have a special module called service so we want to avoid confusing and instead use the term micro-application. Micro-application do not have web layers, they only consist of the application layer and the domain layer.

The Freshcom API are consist of 10 micro applications:

- Identity
- Goods
- File Storage
- CRM
- Balance
- Notification
- Catalogue
- Fulfillment
- Storefront
- Data Trading

## Layered API Exposure

Each layer of the application exposes its API through a specific module, the functions in these specific modules we call API functions.

- Domain layer API is exposed through service modules, for example `BlueJet.Catalogue.Service`
- Application layer API is exposed through the top level module, for example `Catalogue`
- Web layer API is exposed through HTTP.

Each layer should never call non API functions from another layer.

## Micro-application dependency

Each micro-application can depend on other micro-applications. However they are a few rules to follow:

- No circular dependency
- Only use domain layer API functions for cross micro-application dependencies
- Dependency must be explicit by creating an explicit contract. For example if `Catalogue` application wants to use domain layer API of `Goods` it must define a `Catalogue.GoodsService` behaviour to specify which API it depends on. It can then use config variable to set a specific implementation for this behaviour by using the actual `Goods.Service` module. This way, during testing we can swap out the implementation using a mock to make more isolated test.

## Type of modules

### Context Module

Context module is the top level module of the context layer. This module only contain CRUD related functions for example `create_product` or `update_order`. Web layers can only invoke functions in this module.

Function in the context module usually just does 4 things:

- Use the corresponding policy module to authorize the request
- Make the appropriate function calls to service module
- Translate the data returned from service functions
- Construct a response using the data

The default context function implementation is in `BlueJet.Context.Default`, most contexts use these default implementations so the actual code for the context module is very minimum.

### Policy Module

Policy modules contain authorization related functions, each context module should have its own associated policy module for authorizing each context functions. Policy modules only expose 1 function which is the `authorize` function that usually just do the following 3 things:

- Get the role of the user that made the request
- Turns the request to a map of arguments for services if the user role is allowed
- Modify the arguments base on the user role

### Service Module

Service modules are the top layer module of the domain layer, it contain all domain level functions.

### Data Module

Data modules contains functions specifically for a data

### Proxy Module

Proxy modules are modules that contains functions used for access or modify data of other contexts, or to interact with third party services like S3 or Stripe.

### Query Module

