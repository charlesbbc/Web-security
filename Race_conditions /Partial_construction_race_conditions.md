# Partial construction race conditions

Apps create objects in multiple steps, which may introduce a temporary middle state in which the object is exploitable.

### Example

Registering user, app may create it in database and set API key using 2 SQL queries. State where user exists, but their API key is unitialized.

It can return initialized value null or empty string in JSON.

#### PHP:

`param[]=foo` is equivalent to `param = ['foo']`

`param[]=foo&param[]=bar` is equivalent to `param = ['foo', 'bar']`

`param[]` is equivalent to `param = []`

#### Ruby:

`params = {"param"=>{"key"=>nil}}`

This can allow to make authenticated requests without an API Key:

```
GET /api/user/info?user=victim&api-key[]= HTTP/2
Host: vulnerable-website.com
```

Note: Also could be done with password instead of API Key, but passwords are hashed, need to injet a value that makes the hash match the unitialized value.
