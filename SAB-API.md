## Authentication

### 1. Get a refresh token using your credentials

Refresh tokens are similar to API keys in other systems in that they will generally work until revoked, so you only need to do this once.

```
POST /signin
{
  "email": "intake24@intake24.com",
  "password": "Password123"
}
```

You will get the following response:

```
{
  "refreshToken": "eyJ0e..."
}
```

Cache this token somewhere for future API access.

### 2. Get an access token to access API endpoints

An access token is required to access the actual API endpoints. You can get an access token with:

```
POST /refresh
```

with the following header:

```
X-Auth-Token: <your refresh token>
```

You will get the following response:

```
{
  "accessToken": "eyJ0e..."
}
```

By default this token is valid for 15 minutes (this depends on the configuration of your Intake24 instance).

You can either request a new access token every time you need to use an endpoint as an easy solution, or use the recommended way of attempting the API call with the cached access token and requesting a new one if it gets denied with 401.

## Creating or updating respondent accounts

To create one or more respondent user accounts

```
POST /surveys/{survey ID}/users/respondents
```

with an authentication header:

```
X-Auth-Token: <your access token>
```

and the following body:

```
{
  "users": [
    {
      "userName": "external_user_id",
      "password": "password123",
      "name": [],
      "email": [],
      "phone": [],
      "customFields": {}
    },
    ...
  ]
}
```

Note the unusual format for optional fields: they are encoded using arrays where an empty array denotes a missing value and an array with exacly one element denotes a present value, but all fields must always be present in the user description object.

The response is:
```
{
  "users": [
    {
      "userId": 271,
      "surveyId" : "survey123",
      "userName": "external_user_id",
      "urlAuthToken": "iRFcq3zTGeHVLeRjaLWF0vv0P-4NFsvW"
    }
  ]
}
```

Where `users` is an array of objects corresponding to each user object in the request. `userId` is Intake24 internal user ID (required for update/delete operations), `userName` is the external user ID and `urlAuthToken` is the URL-embeddable authentication token required to create personalised links to Intake24.

The personal user link should be in this form:

```
{base Intake24 survey frontend URL}/surveys/{survey ID}?auth=<url-auth-token>
```
