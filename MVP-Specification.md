# MVP Specification

## Pages
- User can sign up with username, name, email and password
- User can log in
- User can log out
- User can edit account settings
  - User can add a profile picture
- User can delete account

- Newsfeed Single Page App:
  - Posts:
    - User can create, read, update and delete their OWN posts
    - User can create and delete their OWN likes on ALL posts
    - User can read likes on ALL posts
    - User can read creatorName on ALL posts
    - User can read creatorProfilePicture on ALL posts

  - Comments:
    - User read comments on ALL posts
    - User can create, update and delete their OWN comments on ALL posts
  - User can delete ANY comments on their OWN posts
  - User can read comments on ALL posts


| object | attribute |
| --- | --- |
| Post | body |
| | creatorName |
| | creatorProfilePicture |
| | timePosted |
| | likes |
| | comments |

| object | attribute |
| --- | --- |
| Comment | body |
| | creatorName |
| | creatorProfilePicture |
| | timePosted |
| | likes |

# MVP Extras
- User has a CRUD profile page
- User can set their group
- User can add friends

## Acebook Themes

- Pets
- Junglebook
- **Aliens** <-- We picked this one
- Fantasy
- Animated TV
- Gothic
- Mythical