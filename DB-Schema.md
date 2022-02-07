## Users
| Column Name      | Datatype |  Details |
| ----------- | ----------- | ----------- |
| id      | int       | pk |
| username      | varchar       | |
| email   | varchar        |
| imageUrl   |  varchar       |
| hashedPassword   |   varchar      |
| createdAt    |  timestamp      |  |
| updatedAt      | timestamp       |  |

## Comments
| Column Name      | Datatype |  Details |
| ----------- | ----------- | ----------- |
| id      | int       | pk |
| userId   | int        |
| songId   |  int       |
| body   |   text   |
| createdAt    |  timestamp      |  |
| updatedAt      | timestamp       |  |
* `userId` references `Users.id`
* `songId` references `Songs.id`


## Songs
| Column Name      | Datatype |  Details |
| ----------- | ----------- | ----------- |
| id      | int       | pk |
| userId   | int       |
| url   |  varchar       |
| title   |   varchar      |
| imageUrl   |   varchar      |
| createdAt    |  timestamp      |  |
| updatedAt      | timestamp       |  |
* `userId` references `Users.id`


![DB Schema](https://i.gyazo.com/c3dadbda84a263998c10634073bd486f.png)

![Code](https://i.gyazo.com/52e6d59aedb5158518fc0913bc7fe53e.png)