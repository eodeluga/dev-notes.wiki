# What is Prisma?

Prisma is an [open source](https://github.com/prisma/prisma) next-generation ORM. It consists of the following parts:

* **Prisma Client**: Auto-generated and type-safe query builder for Node.js & TypeScript
* **Prisma Migrate**: Migration system
* **Prisma Studio**: GUI to view and edit data in your database

Prisma Client can be used in any Node.js (supported versions) or TypeScript backend application (including serverless applications and microservices). This can be a [REST API](https://www.prisma.io/docs/concepts/overview/prisma-in-your-stack/rest), a [GraphQL API](https://www.prisma.io/docs/concepts/overview/prisma-in-your-stack/graphql), a gRPC API, or anything else that needs a database.

# How does Prisma work?

## The Prisma schema

Every project that uses a tool from the Prisma toolkit starts with a [Prisma schema file](https://www.prisma.io/docs/concepts/components/prisma-schema). The Prisma schema allows developers to define their application models in an intuitive data modeling language. It also contains the connection to a database and defines a generator:

**Relational databases**

````
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Post {
  id        Int     @id @default(autoincrement())
  title     String
  content   String?
  published Boolean @default(false)
  author    User?   @relation(fields: [authorId], references: [id])
  authorId  Int?
}

model User {
  id    Int     @id @default(autoincrement())
  email String  @unique
  name  String?
  posts Post[]
}
````

> **Note**: The Prisma schema has powerful data modeling features. For example, it allows you to define "Prisma-level" [relation fields](https://www.prisma.io/docs/concepts/components/prisma-schema/relations) which will make it easier to work with [relations in the Prisma Client API](https://www.prisma.io/docs/concepts/components/prisma-client/relation-queries). In the case above, the posts field on User is defined only on "Prisma-level", meaning it does not manifest as a foreign key in the underlying database.

In this schema, you configure three things:

* **Data source**: Specifies your database connection (via an environment variable)
* **Generator**: Indicates that you want to generate Prisma Client
* **Data model**: Defines your application models

## The Prisma data model

On this page, the focus is on the data model. You can learn more about [Data sources](https://www.prisma.io/docs/concepts/components/prisma-schema/data-sources) and [Generators](https://www.prisma.io/docs/concepts/components/prisma-schema/generators) on the respective docs pages.

### Functions of Prisma models

The data model is a collection of [models](https://www.prisma.io/docs/concepts/components/prisma-schema/data-model#defining-models). A model has two major functions:

* Represent a table in relational databases or a collection in MongoDB
* Provide the foundation for the queries in the Prisma Client API

### Getting a data model

There are two major workflows for "getting" a data model into your Prisma schema:

* Manually writing the data model and mapping it to the database with [Prisma Migrate](https://www.prisma.io/docs/concepts/components/prisma-migrate)
* Generating the data model by [introspecting](https://www.prisma.io/docs/concepts/components/introspection) a database

Once the data model is defined, you can [generate Prisma Client](https://www.prisma.io/docs/concepts/components/prisma-client/working-with-prismaclient/generating-prisma-client) which will expose CRUD and more queries for the defined models. If you're using TypeScript, you'll get full type-safety for all queries (even when only retrieving the subsets of a model's fields).

# Getting started - Quickstart guide

## Prerequisites

You need Node.js v14.17.0 or higher for this guide (learn more about [system requirements](https://www.prisma.io/docs/reference/system-requirements)) and [postgreSQL](https://github.com/eodeluga/dev-notes/wiki/PostgreSQL)

### 1. Create TypeScript project and set up Prisma
As a first step, create a project directory and navigate into it:

````
mkdir hello-prisma 
cd hello-prisma 
````

Next, initialize a TypeScript project using npm:

````
npm init -y 
npm install typescript ts-node @types/node --save-dev 
This creates a package.json with an initial setup for your TypeScript app.
````

Now, create a **_tsconfig.json_** file in the root of your project:

``touch tsconfig.json``
 
With the tsconfig.json file in place, add the following configuration to it:

````
tsconfig.json
{
  "compilerOptions": {
    "sourceMap": true,
    "outDir": "dist",
    "strict": true,
    "lib": ["esnext"],
    "esModuleInterop": true
  }
}
````

Then, install the Prisma CLI as a development dependency in the project:

``npm install prisma --save-dev``

Finally, set up Prisma with the init command of the Prisma CLI:

``npx prisma init --datasource-provider postgresql``

This creates a new prisma directory with your Prisma schema file and configures postgresql as your database provider. It also creates a .env file containing the DATABASE_URL environment variable to store the database connection string.


### 2. Configure database access

[There are two main ways to access the data in a database](#getting-a-data-model), and with that the next steps differ depending on whether you have an existing database or need to create one from scratch.

#### No existing database

* [Create a postgreSQL database](PostgreSQL#creating-a-database)

* Edit the **_.env_** file as appropriate

  ``DATABASE_URL="postgresql://<username>:<password>@localhost:5432/<database_name>"``

* Build the database schema

  Edit the **_prisma/prisma.schema_** file by adding [data models](#functions-of-prisma-models) to it such as the user model as shown

  ````
  // This is your Prisma schema file,
  // learn more about it in the docs: https://pris.ly/d/prisma-schema

  generator client {
    provider = "prisma-client-js"
  }

  datasource db {
    provider = "postgresql"
    url      = env("DATABASE_URL")
  }

  model User {
    id Int @id @default(autoincrement())
    name String
  }
  ````

### Database already exists




## Accessing your database with Prisma Client

### Generating Prisma Client
The first step when using Prisma Client is installing the @prisma/client npm package:

``npm install @prisma/client``
 
Installing the @prisma/client package invokes the prisma generate command, which reads your Prisma schema and generates the Prisma Client code. The code is [generated into the node_modules/.prisma/client folder by default](https://www.prisma.io/docs/concepts/components/prisma-client/working-with-prismaclient/generating-prisma-client#the-prismaclient-npm-package).

After you change your data model, you'll need to manually re-generate Prisma Client to ensure the code inside node_modules/.prisma/client gets updated:

prisma generate 
Using Prisma Client to send queries to your database
Once Prisma Client has been generated, you can import it in your code and send queries to your database. This is what the setup code looks like.

Import and instantiate Prisma Client
import
require
import { PrismaClient } from '@prisma/client'

const prisma = new PrismaClient()
Now you can start sending queries via the generated Prisma Client API, here are a few sample queries. Note that all Prisma Client queries return plain old JavaScript objects.

Learn more about the available operations in the [Prisma Client API reference](https://www.prisma.io/docs/concepts/components/prisma-client).

Retrieve all User records from the database
// Run inside `async` function
const allUsers = await prisma.user.findMany()
Include the posts relation on each returned User object
// Run inside `async` function
const allUsers = await prisma.user.findMany({
  include: { posts: true },
})
Filter all Post records that contain "prisma"
// Run inside `async` function
const filteredPosts = await prisma.post.findMany({
  where: {
    OR: [
      { title: { contains: 'prisma' } },
      { content: { contains: 'prisma' } },
    ],
  },
})
Create a new User and a new Post record in the same query
// Run inside `async` function
const user = await prisma.user.create({
  data: {
    name: 'Alice',
    email: 'alice@prisma.io',
    posts: {
      create: { title: 'Join us for Prisma Day 2020' },
    },
  },
})
Update an existing Post record
// Run inside `async` function
const post = await prisma.post.update({
  where: { id: 42 },
  data: { published: true },
})
Usage with TypeScript
Note that when using TypeScript, the result of this query will be statically typed so that you can't accidentally access a property that doesn't exist (and any typos are caught at compile-time). Learn more about leveraging Prisma Client's generated types on the [Advanced usage of generated types](https://www.prisma.io/docs/concepts/components/prisma-client/advanced-type-safety/operating-against-partial-structures-of-model-types) page in the docs.

Typical Prisma workflows
As mentioned above, there are two ways for "getting" your data model into the Prisma schema. Depending on which approach you choose, your main Prisma workflow might look different.

Prisma Migrate
With Prisma Migrate, Prisma's integrated database migration tool, the workflow looks as follows:

Manually adjust your [Prisma data model](https://www.prisma.io/docs/concepts/components/prisma-schema/data-model)
Migrate your development database using the prisma migrate dev CLI command
Use Prisma Client in your application code to access your database
Typical workflow with Prisma Migrate

To learn more about the Prisma Migrate workflow, see:

[Deploying database changes with Prisma Migrate](https://www.prisma.io/docs/guides/deployment/deploy-database-changes-with-prisma-migrate)
[Developing with Prisma Migrate](https://www.prisma.io/docs/guides/database/developing-with-prisma-migrate)
SQL migrations and introspection
If for some reason, you can not or do not want to use Prisma Migrate, you can still use introspection to update your Prisma schema from your database schema. The typical workflow when using SQL migrations and introspection is slightly different:

Manually adjust your database schema using SQL or a third-party migration tool
(Re-)introspect your database
Optionally [(re-)configure your Prisma Client API](https://www.prisma.io/docs/concepts/components/prisma-client/working-with-prismaclient/use-custom-model-and-field-names))
(Re-)generate Prisma Client
Use Prisma Client in your application code to access your database
Introspection workflow

To learn more about the introspection workflow, please refer the [introspection section](https://www.prisma.io/docs/concepts/components/introspection).