Taskerly authenticates API requests using account-based API Keys and Client Ids. These credentials can be [generated](https://github.com/dianajohnson13/taskerly/wiki/Authentication/_edit#create-an-api-token-and-client-id) and managed from your account's user **Settings**.

Using your API Key and Client Id, you can obtain a one-hour access token to access the API via bearer authorization.

**Authentication Request:**
```
curl -X POST https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/token?apiKey=<api_key>&clientId=<client_id>
```

Don't forget store your API Key in a secure location. Anyone with access to an existing Client Id and API Token pair, or to a valid access token, can access Taskerly’s API as you.


## Generate an API Token and Client Id

1. Go to https://taskerly-client-39d59481d499.herokuapp.com/.
2. Log in or create you account.
3. Go to Settings.
4. Under Developer **Developer Settings > API Key**, select the **Generate** button.

   This opens a modal containing your new `API Key` and associated `Client Id`. 

5. Copy your `API Key` and store it in a secure location, as it will not be visible again. 

   The associated `Client Id` will remain visible on your Settings page under **Developer Settings > API Key**. Both values can be discarded and re-generated.

## Generate an Access Token

To generate a 1 hour access token, run the following `POST` request to `/api/auth/token` with your `API Key` and `Client Id` injected as query parameters `apiKey` and `clientId`.

```
curl -X POST https://taskerly-server-9065de8e6824.herokuapp.com/api/auth/token?apiKey=<api_key>&clientId=<client_id>
```

## Refresh Tokens

_Coming soon_

## Revoke Tokens

_Coming soon_
