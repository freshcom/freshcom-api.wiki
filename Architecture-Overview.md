On a high level, Freshcom API uses a 3 layer architecture, each layer consist of functions grouped in different type of modules.

![](https://user-images.githubusercontent.com/2549257/45907565-433f1680-bdad-11e8-80d0-41b72136719e.png)

Some of these modules are concept from Phoenix Framework, others are specific modules defined in Freshcom to group related functions. The dependency of the layers is always downwards, for example application layer can call API functions in domain layer but can never call functions in the web layer. Also web layer cannot directly call functions in the domain layer.

The responsibility of the layers as follows:

- **Web Layer:** Responsible all HTTP related tasks including authentication.
- **Application Layer**: Responsible for authorizing the request and translating (i18n) the result returned from a service module function.
- **Domain Layer**: Responsible for all domain related logic and keeping all the data consistent.

## Bounded Context

Freshcom API uses bounded context separate different concept within the application and make the relationship between those bounded context very explicit. Each bounded context include the application layer and the domain layer. An example of such bounded context is the Goods Context and the File Storage Context as shown below.

![](https://user-images.githubusercontent.com/2549257/45907636-91541a00-bdad-11e8-91f2-d7dbd35b8c10.png)

Each bounded context can depends on other bounded contexts, however this dependency can only happen in the domain layer. Application layer cannot have dependencies to other bounded context, it can only depends on the domain layer of the same bounded context. When the domain layer need to depend on another bounded context's domain layer API a behaviour must be defined to explicitly specify the API functions it depends on, then the behaviour and the implementation is wire up through config.

Note bounded context is not to be confused with a context module, which is the top level module that expose the API of a bounded context.

The Freshcom API consist of 10 bounded context:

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

## Event

Freshcom API uses a event architecture to reduce the coupling between bounded context. When a domain layer API function is called it may emit one or more events. The emission of event will cause the event handler that is subscribed to that event to be executed, by default all of these event listeners are executed synchronously and in most cases if one of them failed the entire transaction is rolled back. Both the event dispatching and the execution of event listeners happens in the same process, no new process is created. These events are purely for architectural reason and not for performance reasons.

A example of event is "identity:account.reset.success". This event is emitted when the domain layer API function of identity `reset_account/2` is called. Once the function called, it would do all the necessary work within the identity context to reset the test account. However in order to reset a test account all products of that account also need to removed and product is part of the catalogue context. In this case, we cannot make our identity context depends on catalogue otherwise we will have a circular dependency because catalogue already depends on identity for retrieving user related information. So instead of making a direct dependencies we have catalogue listening for this event emitted by identity context and act accordingly. This make our dependency much more manageable and also makes adding new context much easier. 

## Layered API Exposure

Each layer of the application exposes its API through a specific module, the functions in these specific modules are called API functions.

- Domain layer API is exposed through service modules, for example `BlueJet.Catalogue.Service`
- Application layer API is exposed through the context module, for example `BlueJet.Catalogue`
- Web layer API is exposed through HTTP.

Each layer should never call non API functions from another layer.

## Type of modules

### Context Module

Context module is the module that exposes the API of a bounded context. For each bounded context there should only be one context module. This module only contain CRUD related functions for example `create_product` or `update_order`. Web layer can only invoke functions in this module.

Function in the context module usually just does 4 things:

- Use the corresponding policy module to authorize the request
- Make the appropriate function calls to service module
- Translate(i18n) the data returned from service functions
- Construct a response using the data

The default context function implementation is in `BlueJet.Context`, most contexts just use these default implementations so the actual code for the context module is very minimum.

### Policy Module

Policy modules contain authorization related functions, each context module should have its associated policy module for authorizing each context functions. Policy modules only expose 1 function which is the `authorize` function that usually just do the following 2 things:

- Get the role of the user that made the request
- Modify the request according to the role

### Service Module

Service module is the module that exposes the domain layer API. There are many functions in this module have similar name as the context module however they will be some functions that only exist in domain layer. For example `list_product` function in the context module is actually implemented using `list_product` and `count_product` function in the service module. Service module also have default implementation inside `BlueJet.Service`, some service can simply use these default implementation.

### Data Module

Data modules defines a type of data and also contains functions specific for that type of data. Data module should not contain function have side effects. For example no `Repo.update` should not be used, but `Repo.get` is fine. Side effect functions should go to service module instead.

### Proxy Module

Proxy module should contain all the functions that invoke API functions of other bounded context, or to interact with external applications for a specific type of data. For example to create a stripe charge for a payment we have a `create_stripe_charge` function on the `BlueJet.Balance.Payment.Proxy` module.

By grouping these functions to its own module we can easily see the dependencies to other bounded context or external services.

### Query Module

Query module should contain all the functions that make query to the database. Ideally, service module should not actually use functions on `Ecto.Query`, instead it would use query module of a specific type of data.