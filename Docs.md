## app.js
Main file of the app, reads config, connects to database and starts session. Handles index and 404 pages.

## routers/noteRouter.js & routers/userRouter.js
Handle routing to note related and user related pages respectively

## models/note.js models/user.js
Describe structure of note and user records in mongodb respectively

## controllers/noteController.js 
Contains handler functions for routers/noteRouter.js  
user_register_get - renders registration form   
user_register_post - validates user and saves to database  
user_login_get - renders  login form  
user_register_post - validates credentials and starts session for user  
user_logout_get- logs user out  

## controller/userController.js
note_get - gets all notes of a user and lists them
note_details - opens note to edition
note_create_get - renders note creation form
note_create_post -(works partially) assigns note to user and saves it to db
note_delete - (does not work) deletes a note  
note_update - (does not work) updates a note  

## session/
stores sessions in separate files

## views/
contains templates of pages

