Base URL
https://gymsathi.onrender.com/api/auth/login



Login

Method: POST
Request Body:

JSON{
  "email": "rahultrainer@gmail.com",
  "password": "123456"
}

Success Response (200 OK):

{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjY5Y2JmOTUzZjdjOTVmMWE2YzVlMGI5NiIsInJvbGUiOiJ0cmFpbmVyIiwiZ3ltSWQiOiI2OWM5NDRjNjZiMDliNDkzZGJjYzM4MjAiLCJpYXQiOjE3NzQ5NzcyMjAsImV4cCI6MTc3NTA2MzYyMH0.MiyTB1x3nUPiB0efePeMtpEpMGkxNhS9HZb714s6swM",
  "user": {
    "_id": "69cbf953f7c95f1a6c5e0b96",
    "name": "Rahul Trainer",
    "email": "rahultrainer@gmail.com",
    "password": "$2b$10$XIHNYkq9MZhkCN8JtPHUk.egcAiljuiQL57XPwV9UE1Jes7emsP86",
    "role": "trainer",
    "gymId": "69c944c66b09b493dbcc3820",
    "createdBy": "69c944c66b09b493dbcc3822",
    "createdAt": "2026-03-31T16:41:55.951Z",
    "updatedAt": "2026-03-31T16:41:55.951Z",
    "__v": 0
  }
}