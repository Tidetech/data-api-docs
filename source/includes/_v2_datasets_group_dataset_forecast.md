# /v2/datasets/{group}/{dataset}/forecast/

**Summary:** download a dataset's most recent forecast

**Description:** The /v2/datasets/{group}/{dataset}/forecast/ endpoint downloads the most recent forecast as NetCDF, GRIB or an S-100 exchange set. NetCDF is available for every dataset; GRIB and S-100 are available where the dataset's `formats` metadata lists them.

The dataset contains all the parameters listed in `/v2/datasets/{group}/{dataset}/`, and all timesteps between forecast_timestep and end_timestep.

The API will return a 302 Redirect response to an Amazon S3 URL. This URL will only remain valid for a short period of time. You should make a new request to this endpoint, and get a new one-time S3 download URL, every time you need to download the forecast.

**Endpoint** `/v2/datasets/{group}/{dataset}/forecast/`

This endpoint does not allow you to select a spatial or temporal subset of the forecast, select a subset of the dataset bands, or resample the dataset resolution.

**Method** `GET`

<aside class="warning">
The <b><em>global_ocean_surface_temperature</em></b> dataset grid size is too large for GRIBv1 format, and is currently only available to download as a NetCDF file.
</aside>


```shell
curl https://api.tidetech.org/v2/datasets/currents/solent_currents/forecast/ \
  --location \
  --fail \
  --user "my_api_key:my_api_secret" \
  --output solent_forecast.nc
```

```python
import requests

with requests.get(
    "https://api.tidetech.org/v2/datasets/currents/solent_currents/forecast/",
    auth=("my_api_key", "my_api_secret"),
    stream=True,
) as response:
    response.raise_for_status()
    with open("solent_forecast.nc", "wb") as file:
        for chunk in response.iter_content(chunk_size=1024 * 1024):
            file.write(chunk)
```

```javascript
import { writeFile } from "node:fs/promises";

const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");

const response = await fetch("https://api.tidetech.org/v2/datasets/currents/solent_currents/forecast/", {
  headers: { Authorization: `Basic ${credentials}` },
});
if (!response.ok) {
  throw new Error(`Request failed: ${response.status} ${response.statusText}`);
}
await writeFile("solent_forecast.nc", response.body);
```

```csharp
using System.Net.Http.Headers;
using System.Text;

using var client = new HttpClient();
var credentials = Convert.ToBase64String(Encoding.UTF8.GetBytes("my_api_key:my_api_secret"));
client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Basic", credentials);

using var response = await client.GetAsync(
    "https://api.tidetech.org/v2/datasets/currents/solent_currents/forecast/",
    HttpCompletionOption.ResponseHeadersRead);
response.EnsureSuccessStatusCode();
await using var file = File.Create("solent_forecast.nc");
await response.Content.CopyToAsync(file);
```

```r
library(httr)

response <- GET(
  "https://api.tidetech.org/v2/datasets/currents/solent_currents/forecast/",
  authenticate("my_api_key", "my_api_secret"),
  write_disk("solent_forecast.nc", overwrite = TRUE)
)
stop_for_status(response)
```

> Make sure to replace `my_api_key` and `my_api_secret` with your API Key and Secret.


**Parameters**

| Name | Located in | Description | Required | Type |
| ---- | ---------- | ----------- | -------- | ---- |
| group | path | dataset group id | Yes | string |
| dataset | path | dataset id | Yes | string |
| compress | query | "bz2" compression, GRIB only | No | string |
| format | query | "nc", "grb" or "s100" file format, see [File formats](#file-formats) | No | string |

<aside class="notice">
The <em><b>/v2/datasets/{group}/{dataset}/forecast/</b></em> endpoint only supports the following combinations of <em><b>format</b></em> and <em><b>compress</b></em>:
<ul>
    <li><em><b>nc</b></em> with no compression,
    <li><em><b>grb</b></em> with no compression,
    <li><em><b>grb</b></em> with <em><b>bz2</b></em> compression, or
    <li><em><b>s100</b></em> with no compression.
</aside>

**S-100 exchange sets**

`format=s100` downloads the forecast as an S-100 exchange set: a zip of S-111 surface currents and S-104 water levels. See [S-100 exchange sets](#s-100-exchange-sets) for its contents and signing.

```shell
curl "https://api.tidetech.org/v2/datasets/ports/liverpool_currents/forecast/?format=s100" \
  --location \
  --fail \
  --user "my_api_key:my_api_secret" \
  --output liverpool_forecast.zip
```

```python
import requests

with requests.get(
    "https://api.tidetech.org/v2/datasets/ports/liverpool_currents/forecast/",
    params={"format": "s100"},
    auth=("my_api_key", "my_api_secret"),
    stream=True,
) as response:
    response.raise_for_status()
    with open("liverpool_forecast.zip", "wb") as file:
        for chunk in response.iter_content(chunk_size=1024 * 1024):
            file.write(chunk)
```

```javascript
import { writeFile } from "node:fs/promises";

const credentials = Buffer.from("my_api_key:my_api_secret").toString("base64");

const response = await fetch("https://api.tidetech.org/v2/datasets/ports/liverpool_currents/forecast/?format=s100", {
  headers: { Authorization: `Basic ${credentials}` },
});
if (!response.ok) {
  throw new Error(`Request failed: ${response.status} ${response.statusText}`);
}
await writeFile("liverpool_forecast.zip", response.body);
```

```csharp
using System.Net.Http.Headers;
using System.Text;

using var client = new HttpClient();
var credentials = Convert.ToBase64String(Encoding.UTF8.GetBytes("my_api_key:my_api_secret"));
client.DefaultRequestHeaders.Authorization = new AuthenticationHeaderValue("Basic", credentials);

using var response = await client.GetAsync(
    "https://api.tidetech.org/v2/datasets/ports/liverpool_currents/forecast/?format=s100",
    HttpCompletionOption.ResponseHeadersRead);
response.EnsureSuccessStatusCode();
await using var file = File.Create("liverpool_forecast.zip");
await response.Content.CopyToAsync(file);
```

```r
library(httr)

response <- GET(
  "https://api.tidetech.org/v2/datasets/ports/liverpool_currents/forecast/",
  query = list(format = "s100"),
  authenticate("my_api_key", "my_api_secret"),
  write_disk("liverpool_forecast.zip", overwrite = TRUE)
)
stop_for_status(response)
```

**Responses**

| Code | Description |
| ---- | ----------- |
| 200 | Returns raster data in NetCDF or GRIB format, or an S-100 exchange set zip |

> The above commands download the forecast as a NetCDF or GRIB file, or an S-100 exchange set zip
