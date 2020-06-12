# Mongo Database Diagram: 

original_id = Original_id()

## Users: 
- firstName (String)
- lastName (String)
- Email (String)
- Password(encrypted) (String)
- _id = original_id 

| Model | Property |
| --- | --- |
| | _id = original_id |
| | firstName (String) |
| | lastName (String) |
| | Email (String) |
| | Password(encrypted) (String) |
| | profilePicture (Buffer) |

## Posts:
- User_id = original_id 
- Body (String)
- datePosted (Date) 
- Comments { Embedded In }
- PostLikes { Embedded }

## Comments:
  - User_id 
  - datePosted (Date)
  - Body (String)
  - CommentLikes { Embedded } 

## PostLike:
  - Like_id = like_id 
  - User_id
  - datePosted 

## CommentLike: 
  - Like_id = like_id 
  - User_id
  - datePosted

## Justification:

Why we have embedded 'Comments', 'PostLikes' and 'CommentsLike': 
- We will rarely need to find a 'Comment' or 'Like' out of context to a post or a comment 
- It is faster because all comments and likes are loaded in context with the posts or comments they are associated with. There is only one query to the database 

Normalised 'Post' data:
- As we will want to see them out of context to the user. As separate entities ordered by date posted. 

Normalised 'User' data:
- As we will want to see this information in its own context, not necessarily always seeing the posts(with embedded data) linked e.g. The Settings page. 
