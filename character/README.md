📘 ALX GraphQL — Characters API Project
🧾 Project Overview

This project introduces learners to the fundamentals of GraphQL by interacting with a character-based API.
You will write GraphQL queries to:

Retrieve a single character by ID
Retrieve a paginated list of characters

The project uses the characters and character query fields to fetch various details from the API.

📁 Project Structure
alx-graphql-0x00/
│
└── character/
    ├── README.md
    ├── character-id-1.graphql
    ├── character-id-1-output.json
    ├── character-id-2.graphql
    ├── character-id-2-output.json
    ├── character-id-3.graphql
    ├── character-id-3-output.json
    ├── character-id-4.graphql
    ├── character-id-4-output.json
    ├── characters-page-1.graphql
    ├── characters-page-1-output.json
    ├── characters-page-2.graphql
    ├── characters-page-2-output.json
    ├── characters-page-3.graphql
    ├── characters-page-3-output.json
    ├── characters-page-4.graphql
    ├── characters-page-4-output.json

🧩 Task 0 — Query a Specific Character by ID
✅ Objective

Retrieve information about a single character using their ID.

📝 Instruction

Write a GraphQL query using:

character(id: ID!)

Query for the following fields:

id
name
status
species
type
gender

📌 Files Included

character-id-1.graphql
character-id-1-output.json
character-id-2.graphql
character-id-2-output.json
character-id-3.graphql
character-id-3-output.json
character-id-4.graphql
character-id-4-output.json

🧪 Sample Query
query {
  character(id: 1) {
    id
    name
    status
    species
    type
    gender
  }
}

🧩 Task 1 — Query a Paginated List of Characters
✅ Objective

Retrieve a list of characters using pagination.

📝 Instruction

Write a GraphQL query using:

characters(page: Int)


Query for these fields:

id

name

status

image

📌 Files Included

characters-page-1.graphql

characters-page-1-output.json

characters-page-2.graphql

characters-page-2-output.json

characters-page-3.graphql

characters-page-3-output.json

characters-page-4.graphql

characters-page-4-output.json

🧪 Sample Query
query {
  characters(page: 1) {
    results {
      id
      name
      status
      image
    }
  }
}

🚀 How to Run GraphQL Queries

You may use any GraphQL client such as:

GraphiQL

Apollo Studio Explorer

Insomnia

Postman (GraphQL mode)

Just paste your .graphql file contents into the query editor and run.

📚 Learning Outcomes

By completing this project, you will:

Understand GraphQL queries and field selection

Work with GraphQL endpoints

Handle pagination in GraphQL

Interpret JSON responses

Structure project files for API-based tasks

👨‍💻 Author

ALX Student — GraphQL Foundations Project
Part of the ALX Backend Specialization