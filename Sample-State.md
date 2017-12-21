```javascript
// TODO: should follows table data be available on `users` in the front end 
// (e.g. followerIds & followedByIds) or only the db? front end if I want to 
// show follower & followed counts?
{
  entities: {
    users: {
      12: {
        id: 12,
        username: 'sevdali',
        name: 'Sevda',
        coverPhoto: '/some/url/cover-photo-674.png',
        photoIds: [65, 23],
        photoLikeIds: [2],
        currentUserFollows: true,
      },
      13: {
        id: 13,
        username: 'rosalia-catalina',
        name: 'Rosalia',
        coverPhoto: '/some/url/cover-photo-925.png',
        photoIds: [21],
        photoLikeIds: [1],
        currentUserFollows: false,
      },
    },
    photos: {
      1: {
        id: 1,
        author_id: 12,
        likes: 20,
        url: '/some/url/photo-122.png',
        location: null,
        title: 'alla Carbonara',
        description: 'bon appetit',
        currentUserLikes: true,
      },
      2: {
        id: 2,
        author_id: 13,
        likes: 1,
        url: '/some/url/photo-262.png',
        location: 'Barcelona',
        title: 'Park Guell',
        description: null,
        currentUserLikes: false,
      },
    },
  },
  ui: {
    loading: boolean,
    uploading: boolean,
    userProfileDropdown: boolean,
  },
  errors: {
    login: ['Invalid username or password.'],
    permission: ['You do not have permission for that action.'],
    uploadForm: ['Give your photo a title and URL.'],
  },
  session: {
    currentUser: { // user is in `session` slice but not `users` slice
      id: 8,
      username: 'olafur',
      coverPhoto: '/some/url/cover-photo-15322.png',
      photoIds: [],
      photoLikeIds: [16],
      currentUserFollows: false,
    },
  },
}
```