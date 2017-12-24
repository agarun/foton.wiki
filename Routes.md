## HTML Routes

+ `GET / StaticPagesController#root` - houses React root element

## Front-end

+ `/` - landing page if signed out, photo feed if logged in
+ `/feed` - alias for photo feed
+ `/about` - site info (linked to via the navbar and footer)
+ `/login`  
+ `/signup`  
+ `/:username` - user profile 
+ `/:username/manage` - manage (i.e. edit) photos  

**Details**:  
+ User's following & followers list available in React modals.   
+ The upload dialog is also a React modal.  
+ Photo display has a custom route (accessible/linked to by `/photos/:photoId`) and opens a modal gallery. [Example](https://github.com/ReactTraining/react-router/blob/master/website/modules/examples/ModalGallery.js)

**Bonus**  
+ `/discover` - if signed in, see photos prioritized by liked tags, else see random photos

## API Endpoints
### `session`
+ `POST /api/session` - Log in
+ `DELETE /api/session` - Sign out

### `users`
+ `GET /api/users/:userId` - User profile
+ `POST /api/users` - Sign up

### `follows`
+ `POST /api/users/:userId/follow` 
+ `DELETE /api/users/:userId/unfollow`

### `photos`
+ `GET /api/photos` - photo feed for a current user (based on follows)
+ `GET /api/photos/:photoId` - photo display
+ `POST /api/photos/` - upload a photo to the database
+ `PATCH /api/photos/:photoId` - update photo details (location, title, etc.)
+ `DELETE /api/photos/:photoId`

### `likes`
+ `POST /api/photos/:photoId/like` 
+ `DELETE /api/photos/:photoId/unlike`

**Bonus** 
### `tags & taggings`
+ ~~`GET /api/photos/:photoId/tags` - list a photo's tags~~ Photo's tags available by association.
+ `GET /api/tags/:tagId` - list all photos for a specific tag  
+ `POST /api/photos/:photoId/tags` - add a tag to a photo   
+ `DELETE /api/photos/:photoId/tags` - delete a photo's tags   
+ `POST /api/taggings` - create entry in join table between photo & tag  