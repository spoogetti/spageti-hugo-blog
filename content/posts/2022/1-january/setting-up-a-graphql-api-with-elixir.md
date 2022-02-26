---
title: 'Setting up a lightweight GraphQL API with Elixir/Phoenix and React'
tags: ["GraphQL", "Elixir", "React"]
draft: true
date: '2022-01-31'
---

In this article I'll try to detail why and how I set up the stack for my last big school project.

As the title suggests I'll be using Elixir, GraphQL and React to build a lightweight GraphQL API based on an existing SQL database with a few thousands lines.

To build my proof of concept I followed the following guides from which I took _heavy_ inspiration:
- [https://www.howtographql.com/graphql-elixir/0-introduction/](https://www.howtographql.com/graphql-elixir/0-introduction/) for the GraphQL server
- [https://www.howtographql.com/react-apollo/0-introduction/](https://www.howtographql.com/react-apollo/0-introduction/) for the GraphQL client 

They're really masterfully redacted and structured. 

## Why did I choose this stack

I could have worked with the existing database, the existing backend (CakePHP 3.8), the native html/js front.

Most of what I'll explain is pure opinion, but I think most people agree with me.

One of the issues with the legacy code is that it's not very developer friendly. 
The time to develop things in this environment is ludicrous. 
It'll end up being ugly, slow and hard to maintain.

These assertions olds true for the following contexts:
- CakePHP vs Elixir/Phoenix
- Rest API vs GraphQL API
- Native Front vs React

My project is also aimed at trying things and learning new things. 
Going out of my comfort zone.

I'm much more comfortable with SQL, so I created a stored procedures in my database to handle the heavy lifting,
and I just call them in elixir and serve them to my React front through GraphQL.

## The installation procedure

I'll detail the installation procedure for Elixir/Phoenix and React from a windows point of view. 
I believe it's the most restraining OS, and it is fairly similar in others (Linux and MacOS).

### Install Elixir/Phoenix
The process is quite simple, just follow the instructions here [https://elixir-lang.org/install.html#windows](https://elixir-lang.org/install.html).

This first step should have added the `mix` command to your favorite shell.

Then you can follow the instructions here [https://hexdocs.pm/phoenix/installation.html](https://hexdocs.pm/phoenix/installation.html).

You'll need the hex package manager to install Phoenix. 
You can install it with the command `mix local.hex`.
Then you will need the scaffold generator to create your first project. 
You can do it with the command `mix archive.install hex phx_new`

Phoenix is the framework based on the language elixir. 
We can generate the scaffolding for our project with the command `mix phx.new <the name of your project> -<some options you might want>`.

`--database mysql` is the only option I used because I'm using a MySQL database and not a postgres database as specified by default.

#### Install GraphQL libraries

Once you have your project created, you can install the GraphQL libraries with by populating the mix.exs file at the root  with the following:

```elixir
 # Specifies your project dependencies.
 # You can add as many as you want. You should have some of them already installed by default.
 # Type `mix help deps` for examples and options.
 defp deps do
   [
     {:absinthe, "~> 1.6"},
     {:absinthe_plug, "~> 1.5"},
     {:phoenix, "~> 1.5.9"},
     {:phoenix_ecto, "~> 4.1"},
     {:ecto_sql, "~> 3.7.2"},
     {:myxql, "~> 0.6.1"},
     {:phoenix_html, "~> 2.11"},
     {:phoenix_live_reload, "~> 1.2", only: [:dev, :dev_docker]},
     {:phoenix_live_dashboard, "~> 0.4"},
     {:telemetry_metrics, "~> 0.4"},
     {:telemetry_poller, "~> 0.4"},
     {:gettext, "~> 0.11"},
     {:jason, "~> 1.0"},
     {:plug_cowboy, "~> 2.0"},
     {:absinthe_phoenix, "~> 2.0.0"},
     {:cors_plug, "~> 2.0"},
   ]
 end
```

The most important ones are those about absinthe which is the library used to handle the GraphQL.
Please note that the versions may be not the latest ones, it works as is but there may be breaking changes in the last ones, feel free to test it out, I didn't have the courage to do so.

You can then run the command `mix deps.get` to install the dependencies.



### Install React

The front part of my app will be contained in a folder called client.  
The tutorial found here is pretty straight-forward [https://www.howtographql.com/react-apollo/0-introduction/](https://www.howtographql.com/react-apollo/0-introduction/).

I only had to adapt two files for my project:

The package.json file, which contains the dependencies for the front as follows :

```json
{
 "dependencies": {
   "@apollo/client": "^3.5.7",
   "@testing-library/jest-dom": "^5.16.1",
   "@testing-library/react": "^12.1.2",
   "@testing-library/user-event": "^13.5.0",
   "graphql": "^16.2.0",
   "react": "^17.0.2",
   "react-dom": "^17.0.2",
   "react-scripts": "5.0.0",
   "recharts": "^2.1.8",
   "web-vitals": "^2.1.3"
 },
  "devDependencies": {
    "tailwindcss": "^3.0.15"
  }
}
```

Tailwind went alone in the devDependencies section, it's a facultative package.
The apollo client will be the one doing the communication with the GraphQL server.
I'll use recharts to help me build the charts.

Run npm install to install the dependencies once you have updated the package.json file.

The second file I modified to get it to work is the index.js file as follows:

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import './styles/index.css';
import App from './components/App';
import reportWebVitals from './reportWebVitals';

import {
  ApolloProvider,
  ApolloClient,
  createHttpLink,
  InMemoryCache
} from '@apollo/client';

const httpLink = createHttpLink({
  uri: 'http://phoenix:4000/graphql' // my localhost is phoenix because I use docker but yours should be localhost
});

const client = new ApolloClient({
  link: httpLink,
  cache: new InMemoryCache()
});

ReactDOM.render(
  <ApolloProvider client={client}>
    <React.StrictMode>
      <App />
    </React.StrictMode>
  </ApolloProvider>,
  document.getElementById('root')
);
```

And with this you should be able to start programming your first requests, I'll now describe what you have to do on the backend and the frontend accordingly.

### Serve your database through phoenix 

All the action will happen in the directory `lib`.

I already have a database full of data, I only need to generate the corresponding schemas through a command:

`mix phx.gen.embedded Accounts.ApplicationUser firstname:string lastname:string email:string password:string`

`phx.gen.embedded` because I already have my database, and I don't want to have to deal with the migrations. 
Otherwise you will want to play the command :

`mix phx.gen.context Accounts ApplicationUser application_users firstname:string lastname:string email:string password:string`

note: Accounts is the context name, it is used to pack together objects within the same context, if we had a Payment context, we could have a Paypal and Stripe schemas inside. 

if you have migrations to play you must run the command :
`mix ecto.setup` or `mix ecto.migrate`

Next, in the directory <your-app-name>/lib/<your-app-name>_web you will add the schema.ex file as follows:

```elixir
defmodule YourAppNameWeb.Schema do
  use Absinthe.Schema
  import_types(Absinthe.Type.Custom)
  alias PocErgStackWeb.AccountsResolver
  
  object :application_user do
    field :firstname, non_null(:string)
    field :lastname, non_null(:string)
    field :phone, :string
  end
  
  query do
    @desc "Get all application users"
    field :all_application_users, non_null(list_of(non_null(:application_user))) do
      resolve(&AccountsResolver.all_application_users/3)
    end
  end
end
```

The `object` keyword let us define a mapping of the information you'll pass through the GraphQL server.
The query keyword let us define the queries that will be available to the client.

AccountResolver was created with our phx.gen method before, it is present in the file `lib/<your-app-name>_web/accounts_resolver.ex`
