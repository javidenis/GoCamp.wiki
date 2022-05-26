# Users
| Column Name   | data type     |  details       |
| ------------- | ------------- | -------------  |    
| id            | integer       |  not null, primary key  |
| username      | string        |  not null, unique |
| email         | string        |  not null, unique |
| hashedPassword      | string        |  not null  |
| created_at    | datetime      |  not null  |
| updated_at    | datetime      |  not null  |

# Spots
| Column Name   | data type     |  details       |
| ------------- | ------------- | -------------  |    
| id            | integer       |  not null, primary key  |
| name        | string        |  not null,  |
| city       | string        |  not null,  |
| state        | string        |  not null,  |
| image       | string        |  not null,  |
| price       | integer        |  not null |
| description        | string        |  not null,  |
| userId        | integer       |  not null, foreign key |
| created_at    | datetime      |  not null  |
| updated_at    | datetime      |  not null  |

* ```userId``` references Users table

# Reviews
| Column Name   | data type     |  details       |
| ------------- | ------------- | -------------  |    
| id            | integer       |  not null, primary key  |
| userId        | integer       |  not null, foreign key |
| spotId        | integer       |  not null, foreign key |
| description        | string        |  not null,  |
| created_at    | datetime      |  not null  |
| updated_at    | datetime      |  not null  |

* ```userId``` references Users table
* ```spotId``` references Spots table