### Download and Installation

Download [Neo4j Community Edition](http://neo4j.com/download/) <br>
You need to have Java JDK 7 to run Neo4j, see [here](http://neo4j.com/download-thanks/?edition=community&flavour=unix&_ga=1.129477316.914600599.1406079151)

Useful resources [Neo4j Cypher Query Cheat Sheet](http://docs.neo4j.org/refcard/2.1/)

Get familiar with basic elements of Neo4j

Node
--Property (of Node)
--Label (of Node)

Relation
--Property (of Relation)
--Relationship type (i.e. Label)

[start node] -[relationship]-> [end node]

### Hands-on Practice

First, create some nodes and relationships 

```neo4j
CREATE (matrix1:Movie { title : 'The Matrix', year : '1999-03-31' })
CREATE (matrix2:Movie { title : 'The Matrix Reloaded', year : '2003-05-07' })
CREATE (matrix3:Movie { title : 'The Matrix Revolutions', year : '2003-10-27' })
CREATE (keanu:Actor { name:'Keanu Reeves' })
CREATE (laurence:Actor { name:'Laurence Fishburne' })
CREATE (carrieanne:Actor { name:'Carrie-Anne Moss' })
CREATE (keanu)-[:ACTS_IN { role : 'Neo' }]->(matrix1)
CREATE (keanu)-[:ACTS_IN { role : 'Neo' }]->(matrix2)
CREATE (keanu)-[:ACTS_IN { role : 'Neo' }]->(matrix3)
CREATE (laurence)-[:ACTS_IN { role : 'Morpheus' }]->(matrix1)
CREATE (laurence)-[:ACTS_IN { role : 'Morpheus' }]->(matrix2)
CREATE (laurence)-[:ACTS_IN { role : 'Morpheus' }]->(matrix3)
CREATE (carrieanne)-[:ACTS_IN { role : 'Trinity' }]->(matrix1)
CREATE (carrieanne)-[:ACTS_IN { role : 'Trinity' }]->(matrix2)
CREATE (carrieanne)-[:ACTS_IN { role : 'Trinity' }]->(matrix3)
```

Create a user with name of "miao", add a rating from Miao for the movie "the Matrix": her rating on "the Matrix" movie is 5.
CREATE (usermiao:User {name:'miao'})
with usermiao
match (matrix1:Movie {title:'The Matrix'})
CREATE (usermiao)-[:rates{rating:5}]-> (matrix1)

More Practices
Create nodes and relationships
http://docs.neo4j.org/chunked/stable/cypherdoc-create-nodes-and-relationships.html
this tutorial demos creating some Actor nodes, Movie nodes, and their relationships