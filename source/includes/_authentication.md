# Authentication

There are only limited sample datasets available without authentication. To access all datasets enabled in your subscription, you must supply valid authentication details with your request.


## Authenticated access


### API Key and Secret

You can generate as many API keys as you require, and use them across your applications as you desire via the <a href='https://portal.tidetech.org'>Tidetech Portal</a>. Individual API keys can be revoked without removing access for other applications using different API keys. You do not need to expose your password in every deployment of your application. Additionally, API keys are tied to an organisation instead of a user, so if a user is removed from an organisation, any applications they have set up will continue to function using the API key.


### Email address and password

You can also use your email address and password to authenticate your application with the API, although we don't recommend this method because it requires exposing your password everywhere you would like to use the API. Changing your password requires changing it everywhere you have used it, and if your password is exposed once, you can not disable just that one location.

Using an API Key and Secret solves these issues.


### HTTP Basic authentication

```shell
curl https://api.tidetech.org/v2/auth/ \
  --user "my_api_key:my_api_secret"
```

```python
import requests

response = requests.get(
    "https://api.tidetech.org/v2/auth/",
    auth=("my_api_key", "my_api_secret"),
)
response.raise_for_status()
print(response.json())
```

```javascript
const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");

const response = await fetch("https://api.tidetech.org/v2/auth/", {
  headers: { Authorization: `Basic ${credentials}` },
});
if (!response.ok) {
  throw new Error(`Request failed: ${response.status} ${response.statusText}`);
}
console.dir(await response.json(), { depth: null });
```

```csharp
using System.Net.Http.Headers;
using System.Text;

using var client = new HttpClient();
var credentials = Convert.ToBase64String(Encoding.UTF8.GetBytes("my_api_key:my_api_secret"));
client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Basic", credentials);

using var response = await client.GetAsync("https://api.tidetech.org/v2/auth/");
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

```r
library(httr)

response <- GET(
  "https://api.tidetech.org/v2/auth/",
  authenticate("my_api_key", "my_api_secret")
)
stop_for_status(response)
str(content(response))
```

> Make sure to replace `my_api_key` and `my_api_secret` with your API Key and Secret.

> The above command returns json structured like this:

```json
{
  "authenticated_as": {
    "type": "api-key",
    "id": "my_api_key",
    "organisation": "Test organisation"
  }
}
```

Using HTTP Basic authentication is the simplest authentication method, and is widely supported. Send your API key and secret as the username and password, or your email address and password.


## Anonymous access

```shell
curl https://api.tidetech.org/v2/auth/
```

```python
import requests

response = requests.get("https://api.tidetech.org/v2/auth/")
response.raise_for_status()
print(response.json())
```

```javascript
const response = await fetch("https://api.tidetech.org/v2/auth/");
if (!response.ok) {
  throw new Error(`Request failed: ${response.status} ${response.statusText}`);
}
console.dir(await response.json(), { depth: null });
```

```csharp
using var client = new HttpClient();

using var response = await client.GetAsync("https://api.tidetech.org/v2/auth/");
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

```r
library(httr)

response <- GET("https://api.tidetech.org/v2/auth/")
stop_for_status(response)
str(content(response))
```

> The above command returns json structured like this:

```json
{
    "authenticated_as": null
}
```

If you access the API without any authentication details, you will only be able to access the public datasets.


## Browser authentication

To view all of your datasets through the browser you must first authenticate your browser session. You can do this by navigating to <a href='https://api.tidetech.org/v2/?login=true'>https://api.tidetech.org/v2/?login=true</a>, which will provide a login form.
