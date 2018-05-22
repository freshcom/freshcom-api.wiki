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