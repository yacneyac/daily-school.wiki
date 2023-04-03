[JWT](https://jwt.io/) is used for authorization users in the DailySchool.

**Login User**

[![Sign-in page](https://i.postimg.cc/QCY446JX/Screenshot-from-2023-04-03-16-57-21.png)](https://postimg.cc/m1Myhynq)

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

**Refresh Access Token**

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