## Database Schema

### Users Table
| Column           | Data Type    | Constraints                    |
|------------------|--------------|--------------------------------|
| id               | SERIAL       | Primary Key                    |
| username         | VARCHAR(255) | NOT NULL, UNIQUE               |
| email            | VARCHAR(255) | NOT NULL, UNIQUE               |
| hashed_password  | TEXT         | NOT NULL                       |
| created_at       | TIMESTAMP    | Defaults to current time       |

### Scenarios Table
| Column      | Data Type   | Constraints                                            |
|-------------|-------------|--------------------------------------------------------|
| id          | SERIAL      | Primary Key                                            |
| user_id     | INTEGER     | Foreign Key (references `users.id`), ON DELETE CASCADE |
| game_data   | JSONB       | NOT NULL                                               |
| created_at  | TIMESTAMP   | Defaults to current time                               |
| updated_at  | TIMESTAMP   | Auto-updates upon modification                         |

### Database Diagram Schema
![image](https://github.com/user-attachments/assets/cbc0fad0-e9aa-44d3-83b8-071f576cbed4)