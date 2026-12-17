# /v2/datasets/

**Summary:** List available dataset groups

**Description:** The /v2/datasets/ endpoint lists all the dataset groups available
to you and their URLS.

**Endpoint** `/v2/datasets/`

**Method** `GET`


```shell
curl https://api.tidetech.org/v2/datasets/ \
  --user "my_api_key:my_api_secret"
```

```python
import requests

response = requests.get(
    "https://api.tidetech.org/v2/datasets/",
    auth=("my_api_key", "my_api_secret"),
)
response.raise_for_status()
print(response.json())
```

```javascript
const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");

const response = await fetch("https://api.tidetech.org/v2/datasets/", {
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

using var response = await client.GetAsync("https://api.tidetech.org/v2/datasets/");
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

```r
library(httr)

response <- GET(
  "https://api.tidetech.org/v2/datasets/",
  authenticate("my_api_key", "my_api_secret")
)
stop_for_status(response)
str(content(response))
```

> Make sure to replace `my_api_key` and `my_api_secret` with your API Key and Secret.

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | JSON object containing list of group objects |


> The above command returns json structured like this (shortened for brevity):

```json
{
    "data": [
        {
            "type": "group",
            "id": "currents",
            "name": "Currents",
            "description": "Currents",
            "datasets": 10,
            "links": {
                "datasets": "https://api.tidetech.org/v2/datasets/currents/"
            }
        },
        {
            "type": "group",
            "id": "meteorology",
            "name": "Meteorology",
            "description": "Meteorology",
            "datasets": 2,
            "links": {
                "datasets": "https://api.tidetech.org/v2/datasets/meteorology/"
            }
        },
        ...other dataset groups
    ]
}
```
