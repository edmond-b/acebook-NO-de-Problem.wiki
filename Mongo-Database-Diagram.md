Mongo Database Diagram: 

Users: 
- firstName (String)
- lastName (String)
- Email (String)
- Password(encrypted) (String)
- Posts [{body:'i ate breakfast', timestamp: 17052020, likes {}]

Posts: 
- Body (String)
- Timestamp (Date) 
- Likes (Array of like objects)

Likes:
- Owner
- Timestamp
    

 