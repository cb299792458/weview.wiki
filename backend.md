# Backend Routes

## `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

## `videos`
- `GET /api/videos/:videoId` - view video
- `POST /api/videos/` - upload video
- `PATCH /api/videos/:videoId` - edit video
- `DELETE /api/videos/:videoId` - remove video

## `comments`
- `GET /api/comments/:commentId` - show comment
- `POST /api/comments/` - create comment
- `PATCH /api/comments/:commentId` - edit comment
- `DELETE /api/comments/:commentId` - remove comment

## `votes`
- `POST /api/votes/` - create vote
- `DELETE /api/votes/:voteId` - remove vote

## `users`
- `GET /api/users/:userId` - user video index
- `POST /api/users` - sign up