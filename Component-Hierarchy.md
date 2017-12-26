## Root
+ `Root`
  + `App`
    + `Nav`
    + `Main`
    + `Footer`

## Main
+ `Main`
  + `MainLanding`
    + Routes: /

## Nav
+ `Nav`
  + `NavLogo`
  + `NavLinks`
  + `NavContent`
    +  Conditionally render relevant content.
    + Landing Page: `NavSession` only (one of either 'Log in' or 'Sign up')
    + When logged out: `NavSearch`, `NavSession` 
    + When logged in: `NavSearch`, `NavProfile`

**Nav Details**:  
(1) Sticky sidebar varies by page (Profile, Feed, Discover).   
(2) Search, Upload displays vary by page.

## Auth: Create User & Session
+ `LoginFormContainer`, `LoginForm`
  + Routes: /login
+ `SignupFormContainer`, `SignupForm`
  + Routes: /signup

**Session Details**:  
Handle errors for both forms.

## Photos Feed
+ `PhotosFeedContainer`, `PhotosFeed`
  + `PhotosFeedInteract`
  + `PhotosFeedInfo`

## Photo Page
+ `PhotosItemContainer`, `PhotosItem`
  + `PhotosItemInteract`
  + `PhotosItemInfo`

## User Profile
+ `UserProfileContainer`, `UserProfile`
  + Routes: /:username

## Upload
+ `PhotosUpload ` 

## Discover
+ Discover
  + Routes: /discover

## About
+ About
  + Routes: /about
