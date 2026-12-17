# /v2/datasets/{group}/

**Summary:** List available datasets within a group

**Description:** The /v2/datasets/{group}/ endpoint lists all the datasets with
current data, with a small amount of metadata, and URLs for the
endpoints that extract data.

**Endpoint** `/v2/datasets/{group}/`

**Method** `GET`


```shell
curl https://api.tidetech.org/v2/datasets/currents/ \
  --user "my_api_key:my_api_secret"
```

```python
import requests

response = requests.get(
    "https://api.tidetech.org/v2/datasets/currents/",
    auth=("my_api_key", "my_api_secret"),
)
response.raise_for_status()
print(response.json())
```

```javascript
const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");

const response = await fetch("https://api.tidetech.org/v2/datasets/currents/", {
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

using var response = await client.GetAsync("https://api.tidetech.org/v2/datasets/currents/");
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

```r
library(httr)

response <- GET(
  "https://api.tidetech.org/v2/datasets/currents/",
  authenticate("my_api_key", "my_api_secret")
)
stop_for_status(response)
str(content(response))
```

> Make sure to replace `my_api_key` and `my_api_secret` with your API Key and Secret.


**Parameters**

| Name | Located in | Description | Required | Type |
| ---- | ---------- | ----------- | -------- | ---- |
| group | path | dataset group id | Yes | string |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | JSON object containing list of group datasets |


> The above command returns json structured like this (shortened for brevity):

```json
{
    "data": [
        {
            "type": "dataset",
            "id": "baltic_sea_currents",
            "name": "Baltic Sea Currents",
            "group": "Currents",
            "description": "Baltic Sea ocean currents model",
            "resolution_x": 0.028,
            "resolution_y": -0.0167,
            "timestep_duration": "PT3600.0S",
            "formats": ["nc", "grb"],
            "links": {
                "self": "https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/",
                "points": "https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/points/",
                "area": "https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/area/",
                "forecast": "https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/forecast/"
            }
        },
        ...other datasets within the group
    ]
}
```