# /v2/auth/

**Summary:** Check authentication status

**Description:** Check that you have successfully authenticated using the `/v2/auth/` endpoint. See the <a href='#authentication'>Authentication</a> section for more details.

**Endpoint** `/v2/auth/`

**Method** `GET`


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

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | JSON object containing authenticated entity |
| 401 | Unauthorized |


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
