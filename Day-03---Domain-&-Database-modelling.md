## Diagram flow of an Ajax request 

## Domain Model Diagram on Express

|  Object |  Messages   |  
|---------|-------------|
|User     |firstName    |     
|         |lastName | 
|         |password|
|         |email|
|         |_id |
|         |#save()|
|         |#constructor(JSON)|
|         |.delete(JSON, callback)|
|         |.find(JSON, callback) |

|  Object |  Messages   |  
|---------|-------------|
|Post     |user_id|
|         |body|
|         |timestamp|
|         |comments|
|         |likes|
|         |_id|
|         |#save()|
|         |#constructor(JSON)|
|         |.delete(JSON, callback)|
|         |.find(JSON, callback) |


|  Object |  Messages   |  
|---------|-------------|
|Comment  |user_id|
|         |body|
|         |timestamp|
|         |likes|
|         |_id|
|         |#save()|
|         |#constructor(JSON)|
|         |.delete(JSON, callback)|
|         |.find(JSON, callback) |

|  Object |  Messages   |  
|---------|-------------|
|Like     |user_id|
|         |_id|
|         |#save()|
|         |#constructor(JSON)|
|         |.delete(JSON, callback)|
|         |.find(JSON, callback) |



What we learnt today:
* understand the flow better
* how to add a new route
* how to add feature test & unit test
* how to add stuff in the database
* basics of React
* learnt about sprints
* how to use fetch properly
* how to use data that is coming from Ajax request

What we did today:
* installed Jasmine on Node