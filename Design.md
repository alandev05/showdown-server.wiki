# Design

UML class diagram for Showdown: 8 classes and their relations. The data lives in MongoDB Atlas, reached through Mongoose models in `src/models/` of [showdown-server](https://github.com/alandev05/showdown-server).

```mermaid
classDiagram
  class User {
    ObjectId _id
    String username
    String password
    String firstName
    String lastName
    String email
    String phone
    String role
    Star[] starred
    Date createdAt
  }
  class Player {
    String githubHandle
  }
  class Organizer {
    String organization
  }
  class Star {
    Number repoId
    String fullName
    Date createdAt
  }
  class Bot {
    ObjectId _id
    Number repoId
    String fullName
    ObjectId owner
    String status
    String failReason
    Date createdAt
  }
  class Tournament {
    ObjectId _id
    String name
    ObjectId organizer
    Number handsPerMatch
    Number prizePool
    String status
    ObjectId[] entries
    Match[] matches
    Result[] results
    Date createdAt
    Date completedAt
  }
  class Result {
    ObjectId bot
    Number repoId
    String fullName
    ObjectId owner
    Number place
    Number chips
  }
  class Match {
    ObjectId botA
    ObjectId botB
    Number chipsA
    Number chipsB
    Number hands
    Date playedAt
  }
  User <|-- Player
  User <|-- Organizer
  User "1" *-- "*" Star : starred
  Player "1" --> "*" Bot : owns
  Organizer "1" --> "*" Tournament : runs
  Tournament "*" --> "*" Bot : entries
  Tournament "1" *-- "*" Match : matches
  Tournament "1" *-- "*" Result : results
  Match "*" --> "2" Bot : botA and botB
```

| Relationship | Kind | Stored as |
| --- | --- | --- |
| Player owns bots | One to many | `Bot.owner`, the player's id |
| Tournament entries | Many to many | `Tournament.entries`, an array of bot ids |
| Player and Organizer extend User | Inheritance (Mongoose discriminators) | `User.role` |
| Organizer runs tournaments | One to many | `Tournament.organizer` |
| Tournament holds matches | One to many, embedded | `Tournament.matches` |
| Tournament holds results | One to many, embedded | `Tournament.results` |
| User stars repo | One to many, embedded | `User.starred`, keyed by the GitHub repo id |
