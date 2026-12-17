# /v2/datasets/{group}/{dataset}/points/

**Summary:** Point data from dataset

**Description:** The /v2/datasets/{group}/{dataset}/points/ endpoint extracts
data from a dataset at one or more points, for one or more
parameters. The endpoint only accepts POST requests. POST
requests must be in JSON format, with the appropriate
Content-Type: application/json headers set.

**Endpoint** `/v2/datasets/{group}/{dataset}/points/`

**Method** `POST`


```shell
curl https://api.tidetech.org/v2/datasets/waves/global_waves/points/ \
  --user "my_api_key:my_api_secret" \
  --header "Content-Type: application/json" \
  --data '{
    "points": [
      {
        "id": "point01",
        "point": {"type": "Point", "coordinates": [-8.695, 50.079]},
        "timestep": "2026-12-01T06:00:00Z",
        "parameters": ["HTSGW", "DIRPW"]
      }
    ]
  }'
```

```python
import requests

payload = {
    "points": [
        {
            "id": "point01",
            "point": {"type": "Point", "coordinates": [-8.695, 50.079]},
            "timestep": "2026-12-01T06:00:00Z",
            "parameters": ["HTSGW", "DIRPW"],
        },
    ],
}

response = requests.post(
    "https://api.tidetech.org/v2/datasets/waves/global_waves/points/",
    json=payload,
    auth=("my_api_key", "my_api_secret"),
)
response.raise_for_status()
print(response.json())
```

```javascript
const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");
const payload = {
  points: [
    {
      id: "point01",
      point: { type: "Point", coordinates: [-8.695, 50.079] },
      timestep: "2026-12-01T06:00:00Z",
      parameters: ["HTSGW", "DIRPW"],
    },
  ],
};

const response = await fetch("https://api.tidetech.org/v2/datasets/waves/global_waves/points/", {
  method: "POST",
  headers: {
    Authorization: `Basic ${credentials}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify(payload),
});
if (!response.ok) {
  throw new Error(`Request failed: ${response.status} ${response.statusText}`);
}
console.dir(await response.json(), { depth: null });
```

```csharp
using System.Net.Http.Headers;
using System.Net.Http.Json;
using System.Text;

using var client = new HttpClient();
var credentials = Convert.ToBase64String(Encoding.UTF8.GetBytes("my_api_key:my_api_secret"));
client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Basic", credentials);

var payload = new
{
    points = new[]
    {
        new
        {
            id = "point01",
            point = new { type = "Point", coordinates = new[] { -8.695, 50.079 } },
            timestep = "2026-12-01T06:00:00Z",
            parameters = new[] { "HTSGW", "DIRPW" },
        },
    },
};

using var response = await client.PostAsJsonAsync("https://api.tidetech.org/v2/datasets/waves/global_waves/points/", payload);
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

```r
library(httr)

payload <- list(
  points = list(
    list(
      id = "point01",
      point = list(type = "Point", coordinates = c(-8.695, 50.079)),
      timestep = "2026-12-01T06:00:00Z",
      parameters = c("HTSGW", "DIRPW")
    )
  )
)

response <- POST(
  "https://api.tidetech.org/v2/datasets/waves/global_waves/points/",
  authenticate("my_api_key", "my_api_secret"),
  body = payload,
  encode = "json"
)
stop_for_status(response)
str(content(response))
```

> Make sure to replace `my_api_key` and `my_api_secret` with your API Key and Secret.


**Parameters**

| Name | Located in | Description | Required | Type |
| ---- | ---------- | ----------- | -------- | ---- |
| group | path | dataset group id | Yes | string |
| dataset | path | dataset id | Yes | string |
| point | body | coordinates to extract | Yes | Point or MultiPoint |
| timestep | body | timestep to extract data for | Yes | string |
| id | body | user assigned identifier | No | string |
| parameters | body | dataset parameters | No | array of strings |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | JSON object containing a GeoJSON FeatureCollection |

The returned data is a GeoJSON FeatureCollection, with one Feature per Point or MultiPoint sent in. The data for each point will be returned in the `properties` field of the Feature.

<aside class="notice">
If multiple points from a single timestep are required, a request with a single MultiPoint is more efficient than a single request with many Points.
</aside>

<aside class="warning">
Each request sent is only allowed to contain up to a maximum of 500 points. If you need more than this number of points, split the points over multiple requests.
</aside>

> The above command returns json containing GeoJSON point data:

```json
{
    "data": {
        "type": "FeatureCollection",
        "features": [
            {
                "type": "Feature",
                "id": "point01",
                "geometry": {
                    "type": "Point",
                    "coordinates": [-8.695, 50.079]
                },
                "properties": {
                    "dataset": "global_waves",
                    "timestep": "2026-12-01T06:00:00+00:00",
                    "values": {
                        "HTSGW": 4.54,
                        "DIRPW": 247.5
                    }
                }
            }
        ]
    }
}
```
