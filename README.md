[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/rd3t__9M)
# Introduction to Software Systems S26 
## Course Project: Identity-Verified Multiplayer Arena

The assignment is available [here](https://cs6201.github.io/s26/assets/Project.pdf).

[This](https://hackmd.io/@iss-spring-2026/S1WBWzzoWe) is where you can ask questions about it, for which you will receive answers [here](https://hackmd.io/@iss-spring-2026/ryZ_WGzibx).

README.md. Your repository must include a detailed README.md containing:
• Your database schemas and instructions for initialising them.
• The exact commands to start your web server and WebSocket services.
• Any assumptions made during development.

# Identity-Verified Multiplayer Arena
CS6.201 — Introduction to Software Systems, S26

## What This Is

A full-stack real-time multiplayer web application with biometric login. Players authenticate via facial recognition against scraped profile images, then enter a live lobby to challenge each other to Tic-Tac-Toe. Ratings update after every match using the Elo system.

## Stack

Layer - Technology
Backend - FastAPI (Python)
Real-time WebSockets
Relational DB - MySQL 8 (Docker)
Asset DB - MongoDB Atlas
Facial Recognition - face-recognition (dlib)
Containerisation - Docker + Docker Compose

## Project Structure
.
├── main.py # FastAPI app, all routes and (last but definitely not least) WebSocket endpoints
├── db.py # MySQL + MongoDB connection helpers
├── scraper.py # One-time data harvesting script (Phase 1)
├── mysql_schema.sql # MySQL schema (auto-run by Docker on first start)
├── batch_data.csv # Student uid, name, website_url data
├── lobby_classes.py # WebSocket connection manager, Elo logic, and important classes
|
├── docker-compose.yml
├── Dockerfile
|
├── utils/
│   ├── auth.py              # Facial auth pipeline, session management
│   ├── facial_recognition_module.py   # Black-box module (do not modify)
│   └── face_recog_tester.py
|
├── login.html / login.css / login.js
├── lobby.html / lobby.css / lobby.js
├── leaderboard.html / leaderboard.css / leaderboard.js
|
├── tic_tac_toe.py # uneccessary
├── tic_tac.html # unneccessary 
└── styles.css               # Shared styles

### Database Schemas
MySQL — relational_data database

CREATE TABLE IF NOT EXISTS users (
    uid        VARCHAR(50)  PRIMARY KEY,
    name       VARCHAR(100) NOT NULL,
    elo_rating INT          DEFAULT 1200,
    is_online  BOOLEAN      DEFAULT FALSE
);
This is automatically created by Docker on first startup via mysql_schema.sql. You do not need to run this manually.

MongoDB Atlas — ImgAssetStorage_DB database

Collection: results

{
  "uid":         "2025XXXXXX",
  "image_bytes": "<binary image data>"
}
No schema setup needed — MongoDB is schemaless. The scraper populates this collection.


## Environment Setup
Create a .env file in the project root. Never commit this file.

echo ".env" >> .gitignore
.env contents:

### MongoDB Atlas
connection_string=mongodb://username:password@cluster.mongodb.net/?authSource=admin
(add to .env)

### MySQL (used inside Docker — do not change mysql_host)
mysql_host=mysql
mysql_user=root
mysql_password=rootpassword
mysql_database=relational_data
How to get your Atlas connection string:

Go to MongoDB Atlas → your cluster → Connect → Drivers
Copy the connection string
Replace <username> and <password> with your Atlas credentials
Important: use mongodb:// not mongodb+srv:// — the SRV format caused connection issues in Docker


## First-Time Setup

Prerequisites

Docker Desktop installed and running
A MongoDB Atlas cluster with network access set to 0.0.0.0/0 (allow from anywhere)

### Step 1 — Build and start containers
docker compose up --build
This will:

Build the FastAPI app image (takes 10–20 minutes first time due to dlib compilation)
Start MySQL and automatically run mysql_schema.sql to create the users table
Start the FastAPI server on port 8000
Subsequent starts (no code changes):

docker compose up

### Step 2 — Run the scraper (once only)

In a separate terminal, while containers are running:

docker compose exec app python3 scraper.py
This scrapes profile images from each student's website, stores images in MongoDB, and inserts user metadata into MySQL. Only needs to be run once — data persists across restarts via Docker volumes (MySQL) and Atlas (MongoDB).

### Step 3 — Access the app

ipconfig getifaddr en0   # Mac — find your local IP
You (host): http://localhost:8000
Other players (same WiFi): http://<your-local-ip>:8000
Starting Services

### Common Pitfalls
If after loading the website, and attempting to run face auth- it says face not recognized: use mysql, and check if there are any records in the database. If not run python(3) scraper.py to populate the database.

If website not loading, try checking your containers, the app container will be off. Run it, populate database (scraper.py) and do uvicorn main:app --host 0.0.0.0 --port 8000

### Command - What it does
docker compose up --build - First-time build and start
docker compose up - Start normally
docker compose down - Stop everything
docker compose exec app python3 scraper.py - Run scraper (once only)
docker compose exec mysql mysql -u root -prootpassword relational_data -e "SELECT uid, name, is_online, elo_rating FROM users;" - Inspect MySQL data

## Assumptions Made

- All profile images are accessible at <website_url>/images/pfp.jpg
- One person hosts the server; all players connect over the same local network
- MongoDB Atlas network access is set to allow connections from anywhere (0.0.0.0/0)
- The mongodb:// connection string format must be used instead of mongodb+srv:// due to Docker networking constraints
- The facial recognition threshold is 0.7 as set in facial_recognition_module.py
- Face encodings are pre-computed once at server startup via build_encodings_cache() for performance — login attempts after startup are fast, but the first startup takes time proportional to the number of students in the database
- Player Elo ratings start at 1200 (standard chess default)
- A player who disconnects mid-game forfeits the match

# Dependencies

Python packages (installed via Docker):
fastapi, uvicorn, pymongo, mysql-connector-python,
python-dotenv, face-recognition, numpy, pillow,
requests, jinja2
Node packages (leaderboard server):

express, mysql2, cors
Install with:
npm install

# AI Chats and History

## AI Usage

This project used generative AI tools (Claude and Gemini (Student)) for boilerplate generation, HTML/CSS styling, syntax debugging, and Docker configuration assistance. All system architecture, design decisions, and integration logic were independently developed by the team. Full chat logs with prompts and model outputs are attached as required per the AI usage policy.

## Anya
For code: https://claude.ai/share/59fb1331-2ea5-4e2e-9c65-3e784b08f482
For hosting/debugging: https://claude.ai/share/3f7b5f35-9694-4284-a84f-7212330c3950

## Arnav's Chats
Gemini Chats [Student Pro] 
Chronological Order (Oldest First)
[ISSTTT] Fixing Python Build Errors on Mac 
https://gemini.google.com/share/da497bf13d1a

[ISSTTT] NumPy Tic-Tac-Toe Game Implementation 
https://gemini.google.com/share/284dbea50a69

[ISSTTT] dlib Build Failure on macOS 
https://gemini.google.com/share/a37800172d3e

[ISSTTT] MongoDB Upsert Function Correction 
https://gemini.google.com/share/e634d461a6fd

[ISSTTT] Building a Tic-Tac-Toe Lobby 
https://gemini.google.com/share/9912a63bfa3e

[ISSTTT] what error is this? Traceback passed How to fix it? 
https://gemini.google.com/share/9c221eebb42a

[ISSTTT] FastAPI WebSocket Game Connection Management 
https://gemini.google.com/share/49817e532c53

[ISSTTT] Comparing Python Authentication Code 
https://gemini.google.com/share/e6cb41848805

[ISSTTT] Code Review: Facial Recognition Login 
https://gemini.google.com/share/301373555a6e

[ISSTTT] Camera Access: Secure Context Required 
https://gemini.google.com/share/ddbbaa52ca1e

[ISSTTT] Fix Hatchling Package Not Found Error 
https://gemini.google.com/share/1d0f9b801232

[ISSTTT] Docker Compose Cache and Rebuild 
https://gemini.google.com/share/d5ab8322bfa3

[ISSTTT] Uvicorn MongoDB Operation Cancelled Error 
https://gemini.google.com/share/61b9fc3d56fc

[ISSTTT] Docker Compose Startup Successful 
https://gemini.google.com/share/8e608a64a3fe

[ISSTTT] WebSocket Disconnect Error Loop 
https://gemini.google.com/share/d15393a029a8

[ISSTTT] Update Lobby JS for Player List 
https://gemini.google.com/share/a1322a96e98b

[ISSTTT] Docker Build Timeout Error Resolution 
https://gemini.google.com/share/1be35d3f47ef

## Shevani's Chats

Refer this Google Doc
https://docs.google.com/document/d/1lZZ7Fe1MExfZODeU-9toUBUXoG5SkhAcMdTlqjWs_AI/edit?usp=sharing

