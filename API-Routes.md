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

# Posts
***
Users can post, view, edit caption and delete their posts.
- `GET /feed`: posts feed
- `GET /posts/:post_id`: view detailed page
- `POST /posts`: create a post
- `PUT /posts/:post_id`: edit post caption
- `DELETE /posts/:post_id`: delete post

# Comments
***
Users can post, read, edit and delete comments
- `GET /posts/:post_id/comments`: get all comments of a given post
- `POST /posts/:post_id/comments`: create comment in a post
- `PUT /posts/:post_id/comments/:comment_id`: edit post comment
- `DELETE /posts/:post_id/comments/:comment_id`: delete comment



