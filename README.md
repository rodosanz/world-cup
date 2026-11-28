# ⚽ World Cup Database

A relational database project built with **PostgreSQL** to store and query FIFA World Cup match and team data. This project was completed as part of the freeCodeCamp Relational Database Certification.

## 📋 Features

- Store World Cup teams and match results
- Maintain relationships between teams and games
- Import data from a CSV file
- Execute SQL queries to analyze tournament statistics
- Practice database normalization and foreign keys

## 🛠️ Technologies Used

- PostgreSQL
- SQL
- Bash
- Linux Terminal

## 🗄️ Database Structure

### Teams

Stores information about participating teams.

| Column | Type |
|----------|----------|
| team_id | SERIAL PRIMARY KEY |
| name | VARCHAR UNIQUE NOT NULL |

### Games

Stores information about each World Cup match.

| Column | Type |
|----------|----------|
| game_id | SERIAL PRIMARY KEY |
| year | INT NOT NULL |
| round | VARCHAR NOT NULL |
| winner_id | INT NOT NULL |
| opponent_id | INT NOT NULL |
| winner_goals | INT NOT NULL |
| opponent_goals | INT NOT NULL |

## 🔗 Relationships

- `winner_id` references `teams.team_id`
- `opponent_id` references `teams.team_id`

This structure avoids duplicate team records and ensures data consistency.

## 🚀 Project Components

### insert_data.sh

Imports teams and game data from the provided CSV file into the PostgreSQL database.

### queries.sh

Contains SQL queries used to analyze the tournament data and answer project requirements.

### worldcup.sql

Database dump containing the schema and data.

## 📊 Example Queries

### Total number of goals scored by winning teams

```sql
SELECT SUM(winner_goals) FROM games;
```

### Champion of the 2018 World Cup

```sql
SELECT name
FROM teams
JOIN games ON teams.team_id = games.winner_id
WHERE year = 2018
AND round = 'Final';
```

### List of unique teams

```sql
SELECT name
FROM teams
ORDER BY name;
```

## 📂 Project Structure

```text
.
├── insert_data.sh
├── queries.sh
├── games.csv
├── worldcup.sql
└── README.md
```

## 🎓 Certification Project

This project was completed as part of the **freeCodeCamp Relational Database Certification**.

## ✅ Status

Completed

## 👨‍💻 Author

**Rodolfo Sánchez**

GitHub: https://github.com/rodosanz

---

If you found this project interesting, feel free to give it a ⭐ on GitHub.
