## Root
+ Root
  + FotonApp
    + Nav
    + Main
    + Footer

## Main
+ Main
  + MainLanding
    + Routes: /

## Nav
+ Nav
  + Search
  + HeaderLogo
  + HeaderLinks
  + NavSessionContainer, NavSession

**Nav Details**:  
(1) Sticky sidebar varies by page (Profile, Feed, Discover).   
(2) Search, Upload displays vary by page.

## Session
+ SessionFormContainer, SessionForm
  + Routes: /login and /signup

**Session Details**:  
Handle errors for both forms.

## Photos Feed
+ PhotosFeedContainer, PhotosFeed
  + PhotosFeedInteract
  + PhotosFeedInfo

## Photo Page
+ PhotosItemContainer, PhotosItem
  + PhotosItemInteract
  + PhotosItemInfo

## User Profile
+ UserProfileContainer, UserProfile
  + Routes: /:username

## Upload
+ PhotosUpload  
**TODO**: thoughtbot paperclip vs. jQuery file upload? Where will the logic sit?

## Discover
+ Discover
  + Routes: /discover

## About
+ About
  + Routes: /about
