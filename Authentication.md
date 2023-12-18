Taskerly authenticates API requests using account-based API Keys and Client Ids. These credentials can be [generated](https://github.com/dianajohnson13/taskerly/wiki/Authentication/_edit#create-an-api-token-and-client-id) and managed from your account's user **Settings**.

Using your API Key and Client Id, you can obtain a one-hour access token to access the API via bearer authorization.

**Authentication Request:**
```
curl -X POST https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/token?apiKey=<api_key>&clientId=<client_id>
```

Don't forget store your API Key in a secure location. Anyone with access to an existing Client Id and API Token pair, or to a valid access token, can access Taskerly’s API as you.

All API requests should be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure).

## Generate an API Token and Client Id

1. Go to https://taskerly-client-39d59481d499.herokuapp.com/.
2. Log in or create you account.
3. Go to Settings.
4. Under Developer Settings > API Key, select Generate.

## Generate an Access Token

_Coming soon_

## Refresh Tokens

_Coming soon_

## Revoke Tokens

_Coming soon_
