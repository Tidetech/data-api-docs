# File formats

The area and forecast endpoints return gridded data as files. The `format` parameter selects the file format, and `compress` compresses the download. The points endpoint returns JSON.

| Format | `format` | Endpoints | `compress` | Available for |
|-|-|-|-|-|
| NetCDF | `nc` (default) | area, forecast | area: `gz` or `bz2` | all datasets |
| GRIB | `grb` | area, forecast | area: `gz` or `bz2`<br>forecast: `bz2` | datasets whose `formats` include `grb` |
| S-100 exchange set | `s100` | forecast | none | datasets whose `formats` include `s100` |

The `formats` field in each dataset's [metadata](#metadata) lists the formats available for that dataset.

## NetCDF

NetCDF files follow the CF (Climate and Forecast) metadata conventions. Cells without data hold the parameter's `fill_value`, given in the dataset metadata.

## GRIB

GRIB files are GRIB edition 1. Each parameter's GRIB code is given by `grib_code` in the dataset metadata.

<aside class="warning">
The <b><em>global_ocean_surface_temperature</em></b> dataset grid size is too large for GRIBv1 format, and is currently only available to download as a NetCDF file.
</aside>

## S-100 exchange sets

The forecast endpoint can deliver a forecast as an IHO S-100 exchange set, containing S-111 surface currents and S-104 water levels, for loading into ECDIS and other S-100 applications. Request it with `format=s100` for any dataset whose `formats` include `s100`.

The exchange set is a zip named after the forecast, for example `liverpool_currents-20261217000000_20261223233000_20261216234502.zip`. It contains:

- `S100_ROOT/CATALOG.XML`, the exchange set catalogue, and its signature, `S100_ROOT/CATALOG.SIGN`
- S-111 surface current datasets under `S100_ROOT/S-111/DATASET_FILES/`, one per forecast day
- S-104 water level datasets under `S100_ROOT/S-104/DATASET_FILES/`, one per forecast day

The datasets conform to S-111 Edition 2.0.0 and S-104 Edition 2.0.0, and the catalogue to S-100 Edition 5.2. Each forecast is issued as a new set of datasets, with the forecast issue time in every dataset file name. S-104 water levels are relative to local chart datum, the same reference as the `ELEV` parameter in the NetCDF forecast.

### Signing and navigational use

Exchange sets are issued under Tidetech's IHO producer code, `00SY`, which appears in dataset file names. They are signed with a self-signed Tidetech certificate until Tidetech's IHO-signed certificate is issued. The certificate will change at that point; the signing key, and so the public key below, will not.

The datasets are marked as not for navigation.

The signing certificate is included in `S100_ROOT/CATALOG.SIGN`. To confirm that an exchange set was signed by Tidetech, check the certificate against these details:

- Subject: `C=AU, ST=OTHER_DATA_PRODUCER, O=Tidetech, CN=urn:mrn:iho:00SY:60009`
- Certificate SHA-256 fingerprint: `AD:4A:19:71:53:AD:D6:4E:9C:49:3E:90:70:78:D1:26:69:2D:15:FD:90:7E:21:B3:14:78:22:23:34:DE:E4:01`
- Public key SHA-256 (SubjectPublicKeyInfo, base64): `1uJzMPIkTzxFKAR63yZ6L5tpP3WMZMmI/nVhHFZcrXA=`
- Valid until: 17 December 2027

The exchange sets have been loaded successfully in OSI ECPINS, SeaIQ and Navi-Sailor, among other S-100 applications, and can also be read with GDAL.
