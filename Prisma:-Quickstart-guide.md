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