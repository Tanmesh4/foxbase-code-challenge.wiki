## Prisma is used to communicate with graphql

Run:

```sh
npx prisma migrate dev
```
This will ask for name of a migration and will create a version migration for schema changes.
Here you can see how the schema looks like with relations

it will create a *.sql file under prisma/migrations/<initialized migration>/*.sql