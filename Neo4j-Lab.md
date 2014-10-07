### Download and Installation

Download [Neo4j Community Edition](http://neo4j.com/download/) <br>
You need to have Java JDK 7 to run Neo4j, see [here](http://neo4j.com/download-thanks/?edition=community&flavour=unix&_ga=1.129477316.914600599.1406079151)

Useful resources [Neo4j Cypher Query Cheat Sheet](http://docs.neo4j.org/refcard/2.1/)

### Get familiar with basic elements of Neo4j

Node <br>
--Property (of Node) <br>
--Label (of Node) <br>

Relation <br>
--Property (of Relation)<br>
--Relationship type (i.e. Label)<br>

[start node] -[relationship]-> [end node] <br>

### Hands-on Practice

First, create some nodes and relationships (query data is from http://neo4j.com/docs/2.1.5/cypherdoc-finding-paths.html). 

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
```
CREATE (usermiao:User {name:'miao'})
WITH usermiao
match (matrix1:Movie {title:'The Matrix'})
CREATE (usermiao)-[:rates{rating:5}]-> (matrix1)
```

Note we need to use "WITH" as this query first does writing and then does reading. <br>

Create another user "jane", with her ratings on the 3 movies
```
CREATE (userjane:User {name:'jane'})
with userjane
match (matrix1:Movie {title:'The Matrix'}), (matrix2:Movie {title:'The Matrix Reloaded'}), (matrix3:Movie {title:'The Matrix Revolutions'})
CREATE (userjane)-[:rates{rating:4}]-> (matrix1), (userjane)-[:rates{rating:3}]-> (matrix2), (userjane)-[:rates{rating:5}]-> (matrix3)
```

set up friendship between "miao" and "jane"
```
MATCH (usermiao:User {name:'miao'}), (userjane:User{name:'jane'})
CREATE (usermiao) - [:friendWith] -> (userjane)
```

find movies that "jane" has rated but "miao" has not, with "jane"'s ratings larger than 3. "miao" will be recommended with this movies.
```
MATCH (movie:Movie) <- [janerates:rates] - (:User {name:"jane"})
WHERE janerates.rating > 3
RETURN movie
```

If "miao" have other friends other than "jane" (you can add more friends and ratings to "miao" on the graph), recommend "miao" all the movies that her friends has rated higher than 3
```
MATCH (movie:Movie) <- [userrates:rates] - (:User) <- [:friendWith] - (usermiao:User {name:"miao"})
WHERE userrates.rating > 3
RETURN movie
```

Show the path of the above query
```
MATCH p=(movie:Movie) <- [userrates:rates] - (:User) <- [:friendWith] - (usermiao:User {name:"miao"})
WHERE userrates.rating > 3
RETURN p, length(p)
```

### More Practices
Create nodes and relationships<br>
http://docs.neo4j.org/chunked/stable/cypherdoc-create-nodes-and-relationships.html<br>
this tutorial demos creating some Actor nodes, Movie nodes, and their relationships<br><br>

Play with the Movie database<br>
http://neo4j.com/docs/2.1.5/cypherdoc-movie-database.html<br>
It creates several movie and actor nodes and their connections; then match and return subgraphs.<br><br>

Finding path<br>
http://neo4j.com/docs/2.1.5/cypherdoc-finding-paths.html<br><br>

Labels, constraints, and Indexes<br>
http://neo4j.com/docs/2.1.5/cypherdoc-labels.html<br><br>
