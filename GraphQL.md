#Queries to run on grahQL playground

Once you go to localhost:4007, it is a gprahQL playground.
In this playground you can play along with queries and mutations.

## Query

1. getColorChoice: [colorChoice!]!
this is to get all the users responses 
`query{
  getColorChoice{
    id
    colorLocation
    opacityStrength
    opacityKnowledge
    hue
    palette
    
  }
}`
