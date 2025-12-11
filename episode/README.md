📘 ALX GraphQL — Query a Specific Episode by ID
🧾 Project Overview

This project helps learners understand how to query data in GraphQL by retrieving details of a specific episode using its unique ID.
You will use the episode(id: ID!) field from the API to fetch episode information such as:

Episode ID
Episode Name
Air Date
Episode Code (e.g., S01E01)

🎯 Objective

Write a GraphQL query to fetch details of a single episode using its ID.

📌 Instruction
Using the GraphQL field:
episode(id: ID!)

Create a query that retrieves the following fields:
id
name
air_date
episode

Save each query and its output JSON to the appropriate files as required by the project.

🧪 Sample GraphQL Query
Below is a sample query fetching the episode with ID 1:

query {
  episode(id: 1) {
    id
    name
    air_date
    episode
  }
}

📁 Files Included

Your project directory should include the following files:

episode-id-1.graphql
episode-id-1-output.json
episode-id-2.graphql
episode-id-2-output.json
episode-id-3.graphql
episode-id-3-output.json
episode-id-4.graphql
episode-id-4-output.json


Each .graphql file contains the episode query,
and each .json file contains the API response.

📄 Expected Output Format

Each output JSON file should follow this structure:

{
  "data": {
    "episode": {
      "id": "1",
      "name": "Pilot",
      "air_date": "December 2, 2013",
      "episode": "S01E01"
    }
  }
}

🚀 How to Run the Queries

You may use any GraphQL client such as:
Apollo Studio Explorer
GraphiQL
Insomnia
Postman (GraphQL Mode)
Paste your query and execute to view the response.

📚 Learning Outcomes

By completing this task, you gain experience with:
Writing GraphQL queries
Fetching specific resources by ID
Selecting specific fields
Understanding GraphQL response structure

👨‍💻 Author

ALX Student — GraphQL Foundations Project
Part of the ALX Backend Specialization