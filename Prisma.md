## [What is Prisma](https://github.com/eodeluga/dev-notes/wiki/Prisma:-What-is-Prisma)
## [Getting started](https://github.com/eodeluga/dev-notes/wiki/Prisma:-Quickstart-guide)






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