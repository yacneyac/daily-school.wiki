[JWT](https://jwt.io/) is used for authorization users in the DailySchool.

**Login User API:**

```
curl -X 'POST' \
  'http://127.0.0.1:8000/auth/signin' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=&username=t%40t.com&password=pass&scope=&client_id=&client_secret='

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0eXBlIjo",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0eXBlIjoicmVmcmVzaF90b2tlbiIsImV4cCI6MTY4MDU2NDg5MywiaWF",
  "tokenType": "bearer"
}
```
where `accessToken` is used for authorization and `refreshToken` - for receiving a new `accessToken` when the last one is expired.

**Refresh access token**

```
curl -X 'POST' \
  'http://127.0.0.1:8000/auth/refresh-token' \
  -H 'accept: application/json' \
  -H 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0eXBlIjoicmVmcmVzaF90b2tlbiIsImV4cCI6MTY4MDU2NDg5MywiaWF' \
  -d ''

{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0eXBlIjo",
  "tokenType": "bearer"
}
```