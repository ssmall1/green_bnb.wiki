[[(insert path to image here)|Database Schema]]

## `Users`
| **Column Name** | **Data Type** | **Details**                   | 
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| email           | string(75)    | not null, unique              |
| username        | string(30)    | not null, unique              |
| hashedPW        | string.binary | not null                      |
| firstName       | string(50)    | not null                      |
| lastName        | string(50)    | not null                      |
| imageUrl        | string(255)   | not null                      |

- A `user` **.hasMany** `spots`
- A `user` **.hasMany** `bookings`
- A `user` **.hasMany** `reviews`

## `Spots`
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| title           | string(100)   | not null                      | 
| price           | numeric       | not null                      |
| ecoFeatures     | text          | not null                      |
| description     | text          | not null                      |
| imageURL        | string(255)   | not null                      |
| address         | string(50)    | not null, unique              | 
| city            | string(50)    | not null                      | 
| state           | string(50)    | not null                      |  
| country         | string(50)    | not null                      | 
| ownerId         | integer       | not null, foreignKey          |

- A `spot` **.hasMany** `reviews`
- A `spot` **.hasMany** `bookings`
- FOREIGN KEY `ownerId` REFERENCES `Users(id)`

## Bookings
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| bookerId        | integer       | not null, foreignKey          |
| spotId          | integer       | not null, foreignKey          |
| startDate       | datetime      | not null                      | 
| endDate         | datetime      | not null                      | 

- A `booking` **.belongsTo** `user`
- A `booking` **.belongsTo** `spot`
- FOREIGN KEY `bookerId` REFERENCES `Users(id)`
- FOREIGN KEY `spotId` REFERENCES `Spots(id)`

## Reviews
| **Column Name** | **Data Type** | **Details**                   |
|-----------------|---------------|-------------------------------|
| `id`            | integer       | serial, not null, primary key |
| authorId        | integer       | not null, foreignKey          |
| spotId          | integer       | not null, foreignKey          |
| rating          | integer       | not null                      |
| body            | text          | not null                      |

- A `review` **.belongsTo** `user`
- A `review` **.belongsTo** `spot`
- FOREIGN KEY `authorId` REFERENCES `Users(id)`
- FOREIGN KEY `spotId` REFERENCES `Spots(id)`