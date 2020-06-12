# Mongo Database Diagram: 

original_id = Original_id()

## User model: 
| Model | Property |
| --- | --- |
| User | _id = (objectID) |
| | firstName (String) |
| | lastName (String) |
| | Email (String) |
| | Password(encrypted) (String) |
| | profilePicture (Buffer) |

## Post model:
| Model | Property |
| --- | --- |
| Post | _id (objectID) |
| | userID (objectID) |
| | body (String) |
| | datePosted (Date) |
| | Comments (EmbeddedObject) |
| | Likes (EmbeddedObject) |


## Comment model:
| Model | Property |
| --- | --- |
| Comment | _id (objectID) |
| | body (String) |
| | timePosted (Date) |
| | userID (objectID) |
| | Likes (EmbeddedObject) |

## Likes model:
| Model | Property |
| --- | --- |
| Like | _id (objectID) |
| | timeLiked (Date) |
| | userID (objectID) |

## Justification:

**Why have we embedded `Comments` and `Likes` inside `Post` and `Likes` inside `Comments`?**
- We will rarely need to find a 'Comment' or 'Like' out of context to a post or a comment 
- Retrieval will be faster because all comments and likes are loaded in context with the posts or comments they are associated with. There is only one query to the database.

**Why have we normalised the `Post` model?**
- We will want to see posts out of context to the user as separate entities ordered by date posted. 

**Why have we normalised the `User` model?**
- As we will want to see this information in its own context, not necessarily always seeing the posts (with embedded data) linked e.g. The Settings page. 
