Diagram flow of an Ajax request 

Domain Model Diagram on Express

|  Object |  Messages   |  
|---------|-------------|
|User     |firstName    |     
|         |lastName | 
|         |password|
|         |email|
|         |_id |
|         |#save()|
|         |#constructor(JSON)|
|         |.find(JSON, callback) |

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

|Comment  |user_id|
|         |body|
|         |timestamp|
|         |likes|
|         |_id|
|         |#save()|
|         |#constructor(JSON)|
|         |.delete(JSON, callback)|
|         |.find(JSON, callback) |

|Like     |user_id|
|         |_id|
|         |#save()|
|         |#constructor(JSON)|
|         |.delete(JSON, callback)|
|         |.find(JSON, callback) |