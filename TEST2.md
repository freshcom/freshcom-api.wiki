Note: Features mentioned in this page is not yet implemented and only serve as reference to what will be available in the future.

## Installing

Add the following dependency to to your `mix.exs`

```elixir
{:freshcom, "~> 0.2"}
```

Then run the following:

```
$ mix deps.get
$ mix freshcom.migration.install
$ mix ecto.migrate
```

`mix freshcom.migration.install` will copy all of freshcom's migration to your `/priv/repo/migrations` folder. You will need to run this command every time you upgrade freshcom.

## Usage

Once freshcom is installed you can start iex to play around with the modules that freshcom provide to make sure everything is working properly.

```elixir
iex> alias Freshcom.Identity
iex> Identity.Service.create_user(%{account_name: "Starship Inc.", username: "roy", name: "Roy Bao", password: "test1234"})
```

## Building a web layer

Freshcom does not come with web layer, if you want to use a default web layer or want to see an example of how to implement the web layer please see [freshcom_web](). Using Phoenix Framework you can easily implement a controller and build your own customized web layer, below is an example of a phoenix controller you can implement using freshcom.

```elixir
defmodule MyAppWeb.StockableController do
  use MyAppWeb, :controller
  alias Freshcom.Goods

  action_fallback MyAppWeb.FallbackController

  def index(conn, params) do
   result = 
     %Freshcom.Request{}
     |> put_vas(conn)
     |> put_search(conn)
     |> put_filter(conn)
     |> put_pagination(conn)
     |> put_include(conn)
     |> put_locale(conn)
     |> Goods.list_stockable()

    case result do
      {:ok, response} ->
        # ...
      {:error, response} ->
        # ...
    end
  end
end
```
The `put_*` functions used in this example is not part of freshcom and is only here to illustrate one possible way to implement a controller. Please see the documentation of `Freshcom.Request` to see valid keys of a request.

## Customization

Freshcom under the hood uses event sourcing and relies heavily on [commanded](https://github.com/commanded/commanded). If you want to customize the state changing behaviour of freshcom, you will need some basic understanding of event sourcing.

There are two ways to customization freshcom.

1. Using event handler
2. Overriding

### Using Event Handler

Freshcom under the hood uses event sourcing and relies heavily on [commanded](https://github.com/commanded/commanded). The nature of event sourcing means that many event are emitted during the lifecycle of a request. One simple way to customize the behaviour of freshcom is to simply implement a [event handler]() or [process manager]() with your custom logic.

A full list of events and commands available can be found [here]().

### Overriding

Most of the module in freshcom provide you a way to override its default functions in order to customize the business logic.

#### Overriding data module

Data module can be customized by defining a new module that points to the same table, use the default schema and implementation and override the default functions as needed. Lets you want to add a `:supplier_name` to your product and wants to make this field required. You will first have to create your migration using ecto, then create a new module.

```elixir
# lib/my_app/app/catalogue/product.ex

defmodule MyApp.Catalogue.Product do
  use Freshcom.Data  
  alias Freshcom.Catalogue.Product.Default
  
  schema "products" do
    use Default, :schema
    
    field :supplier_name, :string
  end
  
  use Default, :impl
  
  def validate(changeset) do
    changeset
    |> validate_required([:supplier_name])
    |> super()
  end
end
```

Then set the appropriate config to let freshcom use your customized module.

```elixir
config :freshcom, :catalogue,
  module_override: %{Product: MyApp.Product.Stockable}
```

Now the data returned by the `Freshcom.Catalogue.Service` and `Freshcom.Catalogue` will be your custom module namely `MyApp.Catlaogue.Product` instead of the default `Freshcom.Catalogue.Product`.

#### Overriding service module

Overriding service module is very similar to overriding data module. Just define a new module and use the default implementation and override the functions as needed. Lets you want to change of updating product.

```elixir
# lib/my_app/app/catalogue/service.ex

defmodule MyApp.Catalogue.Service do
  use Freshcom, :service
  use Freshcom.Catalogue.Service.Default
  
  def update_product(identifiers, fields, opts) do
    # do your thing here...
  end
end
```

Then set the appropriate config to let freshcom use your customized module.

```elixir
config :freshcom, :catalogue,
  module_override: %{Service: MyApp.Catalogue.Service}
```

Note that service module functions often contain complex logic, if you are not eventually calling `super` then we recommend you read through the source code of the default implementation to make sure you are not forgetting to implement business logic that other module may depend on for example including related resource and dispatching the appropriate event. If you are just preprocessing some arguments and eventually calling `super` then you do not need to worry about this.