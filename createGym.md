Base URL
https://gymsathi.onrender.com/api/gyms


Method: POST
Request Body:

{
  "gymName": "Iron Paradise Gym",
  "gymEmail": "ironparadise@example.com",
  "gymPassword": "123456",
  "monthlyFee": 1500,
  "yearlyFee": 15000
}

header :=

Authorization:

(jwt token ) ex=> eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Yzk0NGM2NmIwOWI0OTNkYmNjMzgyMiIsInJvbGUiOiJvd25lciIsImd5bUlkIjoiNjljOTQ0YzY2YjA5YjQ5M2RiY2MzODIwIiwiaWF0IjoxNzc0OTczODk3LCJleHAiOjE3NzUwNjAyOTd9.ohFZwsgDe8g5XqoKUHx3OADuOad6JQULLyR4pdSmScY

Content-Type: application/json


Success Response (200 OK):

{
  "gymName": "Iron Paradise Gym",
  "ownerId": "69c944c66b09b493dbcc3822",
  "monthlyFee": 1500,
  "yearlyFee": 15000,
  "_id": "69cbf595f7c95f1a6c5e0b8f",
  "createdAt": "2026-03-31T16:25:57.503Z",
  "updatedAt": "2026-03-31T16:25:57.503Z",
  "__v": 0
}