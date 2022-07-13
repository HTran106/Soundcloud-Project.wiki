## Minimum Viable Product

***

Soundcloud-Clone is a web application that was inspired by Soundcloud, built using React/Redux, Node.js, Sequelize, SQLite3, Postgres, Express.js, bcrypt, csurf, and React h5 audio player.

Minimal design should allow users to:
- [x] Create an account
- [x] Log in and Log out
- [x] Have a guest user
- [x] Upload audio to create new tracks
- [x] Create, play, update, and delete tracks
- [x] Create, play, update, and delete albums
- [x] Search for songs

## Backend Db Schema:
* [DB schema](https://soundcloud-files-hdt.s3.us-west-1.amazonaws.com/db-diagram.JPEG)

## Implementation Timeline

***

### Phase 1: Create all the necessary models using Sequelize and db diagram I created on Dbdiagram.io(1 day)

In this phase I will create my db schema and create models/migrations/seeders needed for this project.
<br/><br/>

### Phase 2: Backend route setup with User Authentication and Express.js(2 days)

I will begin implementing all the necessary routes for every feature possible and user authentication routes using BCrypt.
<br/><br/>

### Phase 3: Frontend Authentication and setup(1 day)

In phase 3, I will begin setting up log in routes and sign up using react/redux and csurf, creating all the necessary reducers and thunk actions for all my CRUD actions for the Songs and Albums feature.
<br/><br/>

### Phase 4: Create functional components using React for my Songs and Albums feature then styling them(3 days)

Phase 4 will focus mainly on creating the layout of each page and also adding functional buttons, then styling them with css.
<br/><br/>

### Phase 5: Search(.5 day)

In this phase, I will introduce the search songs feature which routes to a new component that will show the results of the search.  Each result will have an individual play button that is connected to a single React H5 Audio Player.
<br/><br/>

### Phase 6: Deployment(.5 day)

It's time to deploy my application to Heroku and make sure everything works.
<br/><br/>

## Bonus Features(TBD)
- [ ] Comments
- [ ] Likes
- [ ] Followers
- [ ] Playlists
- [ ] Uploaded date
- [ ] Download
- [ ] Amount of times a track has been played
