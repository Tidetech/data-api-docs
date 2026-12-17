# /v2/datasets/{group}/{dataset}/area/

**Summary:** Raster data from a dataset

**Description:** The /v2/datasets/{group}/{dataset}/area/ endpoint extracts data from a dataset over an entire area. The endpoint only accepts POST requests. POST requests must be in JSON format, with the appropriate Content-Type: application/json headers set.

**Endpoint** `/v2/datasets/{group}/{dataset}/area/`

**Method** `POST`

<aside class="notice">
The <a href="#v2-datasets-group-dataset-forecast">/v2/datasets/{group}/{dataset}/forecast/</a> endpoint is more efficient for downloading the most recent forecast for a dataset.
</aside>

<aside class="warning">
The <b><em>global_ocean_surface_temperature</em></b> dataset grid size is too large for GRIBv1 format, and is currently only available to download as a NetCDF file.
</aside>


```shell
curl https://api.tidetech.org/v2/datasets/meteorology/global_meteorology/area/ \
  --fail \
  --user "my_api_key:my_api_secret" \
  --header "Content-Type: application/json" \
  --data '{
    "start_timestep": "2026-12-01T00:00:00Z",
    "end_timestep": "2026-12-01T06:00:00Z",
    "parameters": ["UGRD", "VGRD"],
    "polygon": {
      "type": "Polygon",
      "coordinates": [[
        [-1.2732, 50.8536],
        [-1.708, 50.665],
        [-1.2732, 50.502],
        [-0.8165, 50.6691],
        [-1.2732, 50.8536]
      ]]
    }
  }' \
  --output global_met.nc
```

```python
import requests

payload = {
    "start_timestep": "2026-12-01T00:00:00Z",
    "end_timestep": "2026-12-01T06:00:00Z",
    "parameters": ["UGRD", "VGRD"],
    "polygon": {
        "type": "Polygon",
        "coordinates": [
            [
                [-1.2732, 50.8536],
                [-1.708, 50.665],
                [-1.2732, 50.502],
                [-0.8165, 50.6691],
                [-1.2732, 50.8536],
            ],
        ],
    },
}

with requests.post(
    "https://api.tidetech.org/v2/datasets/meteorology/global_meteorology/area/",
    json=payload,
    auth=("my_api_key", "my_api_secret"),
    stream=True,
) as response:
    response.raise_for_status()
    with open("global_met.nc", "wb") as file:
        for chunk in response.iter_content(chunk_size=1024 * 1024):
            file.write(chunk)
```

```javascript
import { writeFile } from "node:fs/promises";

const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");
const payload = {
  start_timestep: "2026-12-01T00:00:00Z",
  end_timestep: "2026-12-01T06:00:00Z",
  parameters: ["UGRD", "VGRD"],
  polygon: {
    type: "Polygon",
    coordinates: [
      [
        [-1.2732, 50.8536],
        [-1.708, 50.665],
        [-1.2732, 50.502],
        [-0.8165, 50.6691],
        [-1.2732, 50.8536],
      ],
    ],
  },
};

const response = await fetch("https://api.tidetech.org/v2/datasets/meteorology/global_meteorology/area/", {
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
await writeFile("global_met.nc", response.body);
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
    start_timestep = "2026-12-01T00:00:00Z",
    end_timestep = "2026-12-01T06:00:00Z",
    parameters = new[] { "UGRD", "VGRD" },
    polygon = new
    {
        type = "Polygon",
        coordinates = new[]
        {
            new[]
            {
                new[] { -1.2732, 50.8536 },
                new[] { -1.708, 50.665 },
                new[] { -1.2732, 50.502 },
                new[] { -0.8165, 50.6691 },
                new[] { -1.2732, 50.8536 },
            },
        },
    },
};

using var request = new HttpRequestMessage(HttpMethod.Post, "https://api.tidetech.org/v2/datasets/meteorology/global_meteorology/area/")
{
    Content = JsonContent.Create(payload),
};
using var response = await client.SendAsync(request, HttpCompletionOption.ResponseHeadersRead);
response.EnsureSuccessStatusCode();
await using var file = File.Create("global_met.nc");
await response.Content.CopyToAsync(file);
```

```r
library(httr)

payload <- list(
  start_timestep = "2026-12-01T00:00:00Z",
  end_timestep = "2026-12-01T06:00:00Z",
  parameters = c("UGRD", "VGRD"),
  polygon = list(
    type = "Polygon",
    coordinates = list(list(
      c(-1.2732, 50.8536),
      c(-1.708, 50.665),
      c(-1.2732, 50.502),
      c(-0.8165, 50.6691),
      c(-1.2732, 50.8536)
    ))
  )
)

response <- POST(
  "https://api.tidetech.org/v2/datasets/meteorology/global_meteorology/area/",
  authenticate("my_api_key", "my_api_secret"),
  body = payload,
  encode = "json",
  write_disk("global_met.nc", overwrite = TRUE)
)
stop_for_status(response)
```

> Make sure to replace `my_api_key` and `my_api_secret` with your API Key and Secret.


**Parameters**

| Name | Located in | Description | Required | Type |
| ---- | ---------- | ----------- | -------- | ---- |
| group | path | dataset group id | Yes | string |
| dataset | path | dataset id | Yes | string |
| polygon | body | area to be extracted | No | Polygon or MultiPolygon |
| start_timestep | body | start timestep | Yes | string ISO8601 |
| end_timestep | body | end timestep | Yes | string ISO8601 |
| parameters | body | dataset parameters | No | array of strings |
| lon_resolution | body | resampled longitudinal resolution | No | float |
| lat_resolution | body | resampled latitudinal resolution | No | float |
| compress | body | "gz" or "bz2" compression | No | string |
| format | body | "nc" or "grb" file format, see [File formats](#file-formats) | No | string |

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | Returns raster data in GRIB or NetCDF format |

> The above command returns area data in GRIB or NetCDF format