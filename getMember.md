Base URL
https://gymsathi.onrender.com/api/members


Method: GET


header :=

Authorization:

(jwt token ) ex=> eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Yzk0NGM2NmIwOWI0OTNkYmNjMzgyMiIsInJvbGUiOiJvd25lciIsImd5bUlkIjoiNjljOTQ0YzY2YjA5YjQ5M2RiY2MzODIwIiwiaWF0IjoxNzc0OTczODk3LCJleHAiOjE3NzUwNjAyOTd9.ohFZwsgDe8g5XqoKUHx3OADuOad6JQULLyR4pdSmScY

Content-Type: application/json


Success Response (200 OK):
[
  {
    "_id": "69cbffadcd3243a30c647516",
    "name": "Rahul Sharma",
    "phone": "9876543210",
    "gymId": "69c944c66b09b493dbcc3820",
    "plan": "monthly",
    "totalFees": 1200,
    "paidAmount": 0,
    "remainingAmount": 1200,
    "startDate": "2026-04-01T00:00:00.000Z",
    "endDate": "2026-05-01T00:00:00.000Z",
    "status": "active",
    "addedBy": "69c944c66b09b493dbcc3822",
    "createdAt": "2026-03-31T17:09:01.243Z",
    "updatedAt": "2026-03-31T17:09:01.243Z",
    "__v": 0
  }
]