#Queries to run on grahQL playground

Once you go to localhost:4007, it is a gprahQL playground.
In this playground you can play along with queries and mutations.

## Query

1. getColorChoice: [colorChoice!]!

This will return all the user data

![Screenshot 2023-06-30 at 1 31 20 AM](https://github.com/Tanmesh4/foxbase-code-challenge/assets/49235802/6599f410-ffa6-4f1c-b486-a370895321f3)

2. getDisplayProduct: [DisplayProducts!]!

This will return all the products available for recommendation to user

![Screenshot 2023-06-30 at 1 34 02 AM](https://github.com/Tanmesh4/foxbase-code-challenge/assets/49235802/66a3f9f2-9208-4428-a21e-248db5c50328)

3. getSpecificProducts(ids: [Int!]!): [DisplayProducts!]!

This will return data of specific requested id's. We need to pass a variable as shown

![Screenshot 2023-06-30 at 1 35 57 AM](https://github.com/Tanmesh4/foxbase-code-challenge/assets/49235802/4d8c497f-2224-4419-a2ae-69cde7c36de6)

## Mutation


