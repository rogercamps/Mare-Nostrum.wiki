# Splash
***
This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.

- `GET /`

# Auth/Users
***
Users can sign up, log in, or log in as demo user.

- `GET /signup`
- `POST /signup`
- `GET /login`
- `POST /login`

# Posts / Photos
***
Users can post, view, edit caption and delete their posts.
- `GET /feed`: photos feed
- `GET /photos/:photo_id`: view detailed page
- `POST /photos`: post a photo
- `PUT /photos/:photo_id`: edit photo caption
- `DELETE /photos/:photo_id`: delete photo

# Comments
***
Users can post, read, edit and delete comments
- `GET /photos/:photo_id/comments`: get all comments of a given photo
- `POST /photos/:photo_id/comments`: post comment in a photo
- `PUT /photos/:photo_id/comments/:comment_id`: edit photo comment
- `DELETE /photos/:photo_id/comments/:comment_id`: delete comment



