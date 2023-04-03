[JWT](https://jwt.io/) is used for authorization users in the DailySchool.

/auth/signin

curl -X 'POST' \
  'http://127.0.0.1:8000/auth/signin' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=&username=t%40t.com&password=pass&scope=&client_id=&client_secret='

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0eXBlIjoiYWNjZXNzX3Rva2VuIiwiZXhwIjoxNjgwNTMwNjkzLCJpYXQiOjE2ODA1Mjg4OTMsInN1YiI6InRAdC5jb20ifQ.a9IbUqtm2nx4S8L_WSWS6puTZ1TUPgJhIFUGbl2zw14",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0eXBlIjoicmVmcmVzaF90b2tlbiIsImV4cCI6MTY4MDU2NDg5MywiaWF0IjoxNjgwNTI4ODkzLCJzdWIiOiJ0QHQuY29tIn0.zgdFk46FjMSVmMCyMVetQ26DYoA-JDbSbD-nTHjDGbg",
  "tokenType": "bearer"
}