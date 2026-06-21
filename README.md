# Sparkify Data Modeling with PostgreSQL

## Project Summary
Sparkify wants to better understand their users' listening habits. This project 
builds a PostgreSQL database and ETL pipeline to make that analysis possible. 
By organizing song play data into a structured relational database, Sparkify can 
query which songs are being played, by whom, and when.

## How to Run the Scripts
Run the following commands in order from the terminal:

1. Create the database and tables:
   python create_tables.py

2. Run the ETL pipeline to load all data:
   python etl.py

3. Verify the results by running all cells in test.ipynb

## Files in the Repository
- sql_queries.py: All SQL statements for dropping, creating, and inserting 
  into tables, plus the song lookup query used during ETL.
- create_tables.py: Drops any existing tables and creates the five tables fresh.
- etl.py: Ingests raw JSON log and song files and loads them into the five 
  relational tables.
- test.ipynb: Sanity checks to verify tables were created and populated correctly.

## Schema Design

### Fact Table
- songplays: Records of song play events filtered to NextSong page actions.

### Dimension Tables
- users: Registered users of the Sparkify app.
- songs: Songs available in the music database.
- artists: Artists in the music database.
- time: Timestamps broken into hour, day, week, month, year, and weekday.

## Database Schema
A star schema was chosen because of the heavy analytical workload. It allows 
Sparkify to run queries against the central songplays fact table and join only 
the dimension tables needed, without complex multi-table joins. This makes 
answering questions about user listening habits fast and straightforward.