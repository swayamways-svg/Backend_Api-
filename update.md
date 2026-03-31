Base URL
https://gymsathi.onrender.com/api/members/:id    <- member id


Method: PUT
Request Body:

{
  "name": "Amit Sharma",
  "phone": "8888888888",
  "totalFees": 2000,
  "plan": "yearly",
  "startDate": "2026-04-01",
  "endDate": "2027-04-01",
  "paidAmount": 500,
  "remainingAmount": 1500,
  "status": "active"
}

header :=

Authorization:

(jwt token ) ex=> eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Yzk0NGM2NmIwOWI0OTNkYmNjMzgyMiIsInJvbGUiOiJvd25lciIsImd5bUlkIjoiNjljOTQ0YzY2YjA5YjQ5M2RiY2MzODIwIiwiaWF0IjoxNzc0OTczODk3LCJleHAiOjE3NzUwNjAyOTd9.ohFZwsgDe8g5XqoKUHx3OADuOad6JQULLyR4pdSmScY

Content-Type: application/json


Success Response (200 OK):

{
  "_id": "69cbf679f7c95f1a6c5e0b92",
  "name": "Amit Sharma",
  "phone": "8888888888",
  "gymId": "69c944c66b09b493dbcc3820",
  "plan": "yearly",
  "totalFees": 2000,
  "paidAmount": 500,
  "remainingAmount": 1500,
  "startDate": "2026-04-01T00:00:00.000Z",
  "endDate": "2027-04-01T00:00:00.000Z",
  "status": "active",
  "addedBy": "69c944c66b09b493dbcc3822",
  "createdAt": "2026-03-31T16:29:45.170Z",
  "updatedAt": "2026-03-31T17:08:55.310Z",
  "__v": 0
}