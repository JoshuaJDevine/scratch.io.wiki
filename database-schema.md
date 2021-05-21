https://dbdiagram.io/d/608054ecb29a09603d118656
```
Table users {
  userId int [pk, increment] // auto-increment
  username string [not null]
  email string [not null, unique]
  hashedPassword string [not null, unique]
  lookingForTeam Bool [not null]
  blurb text
  website string
  github string
  profilePictureURL string
}
Table teams {
  teamId integer [pk, not null]
  name string [not null]
  blurb text
  avatar string
  website string
  github string
  recruiting bool [not null]
}
Table games {
  gameId integer [pk, not null]
  gameJamId integer [not null]
  name string [not null]
  blurb text
  avatar string
  website string
  github string
  url string
}
Table gameJams {
  gameJamId integer [pk, not null]
  theme string [not null]
  blurb text
  avatar string
  website string
  github string
  userLimit integer [not null]
  startDate date [not null]
  endDate date [not null]
  desc string [not null]
}
Table users_skills {
  userId integer [not null]
  skillId integer [not null]
}
Table skills {
  skillId integer [not null]
  name string [not null]
}

Table users_teams {
  teamId integer [not null]
  userId integer [not null]
  isTeamAdmin boolean [not null]
}
Table users_games {
  userId integer
  gameId integer
}
Table games_gamejams {
  gameId integer
  gamejamId integer
  placement integer
}
Table gameJams_teams {
  gamejamId integer [not null]
  teamId integer [not null]
}
Table skills_teams {
  teamId integer [not null]
  skillId integer [not null]
}



Ref: users.userId < users_games.userId
Ref: users.userId < users_teams.userId

ref: teams.teamId < users_teams.teamId
ref: teams.teamId < gameJams_teams.teamId

ref: gameJams.gameJamId < gameJams_teams.gamejamId
ref: gameJams.gameJamId < games_gamejams.gamejamId

ref: games.gameId < users_games.gameId
ref: games.gameJamId < games_gamejams.gameId


ref: users.userId < users_skills.userId
ref: skills.skillId < users_skills.skillId

ref: teams.teamId < skills_teams.teamId
ref: skills.skillId < skills_teams.skillId
```