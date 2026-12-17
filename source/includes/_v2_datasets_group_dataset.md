# /v2/datasets/{group}/{dataset}/

**Summary:** Dataset metadata

**Description:** The /v2/datasets/{group}/{dataset}/ endpoint returns all the
available metadata for that dataset.

**Endpoint** `/v2/datasets/{group}/{dataset}/`

**Method** `GET`

<aside class="notice">
See the <a href='#metadata'>Metadata</a> section for more details.
</aside>

```shell
curl https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/ \
  --user "my_api_key:my_api_secret"
```

```python
import requests

response = requests.get(
    "https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/",
    auth=("my_api_key", "my_api_secret"),
)
response.raise_for_status()
print(response.json())
```

```javascript
const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");

const response = await fetch("https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/", {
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

using var response = await client.GetAsync("https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/");
response.EnsureSuccessStatusCode();
Console.WriteLine(await response.Content.ReadAsStringAsync());
```

```r
library(httr)

response <- GET(
  "https://api.tidetech.org/v2/datasets/currents/baltic_sea_currents/",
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
| dataset | path | dataset id | Yes | string |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | JSON object containing dataset metadata |


> The above command returns json structured like this:


```json
{
    "data": {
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
        },
        "parameters": [
            {
                "id": "UOGRD",
                "long_name": null,
                "description": "u-component of current",
                "grib_code": 49,
                "var_code": 49,
                "units": "m/s",
                "unit_long": "Metres per second",
                "fill_value": -9999
            },
            {
                "id": "VOGRD",
                "long_name": null,
                "description": "v-component of current",
                "grib_code": 50,
                "var_code": 50,
                "units": "m/s",
                "unit_long": "Metres per second",
                "fill_value": -9999
            }
        ],
        "start_timestep": "2019-05-26T12:00:00+00:00",
        "end_timestep": "2020-05-30T23:00:00+00:00",
        "forecast_timestep": "2020-05-26T00:00:00+00:00",
        "dataset_bounds": {
            "lon_min": 9.023,
            "lon_max": 30.499,
            "lat_min": 52.9909,
            "lat_max": 65.9
        }
    }
}
```
