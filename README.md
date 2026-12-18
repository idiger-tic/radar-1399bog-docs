# IDIGER Meteorological Radar Data — Station 1399BOG

## Directory & Naming Convention
- S3 layout: `radar/1399BOG/YYYY/MM/YYYYMMDD/1399BOG-YYYYMMDD-HHMMSS-PPIVol-XXXX.nc.gz`
- Example: `radar/1399BOG/2026/11/20261107/1399BOG-20261107-233419-PPIVol-0230.nc.gz`

## Requirements

```bash
pip install arm-pyart boto3 numpy xarray
```

## Py-ART Read & Extraction Example
```python
import gzip
import os
import tempfile
import boto3
from botocore import UNSIGNED
from botocore.config import Config
import pyart


def download_from_s3_anon(bucket: str, key: str, out_gz_path: str) -> str:
    s3 = boto3.client("s3", config=Config(signature_version=UNSIGNED))
    s3.download_file(bucket, key, out_gz_path)
    return out_gz_path


def gunzip_to_temp(gz_path: str) -> str:
    fd, nc_path = tempfile.mkstemp(suffix=".nc")
    os.close(fd)
    with gzip.open(gz_path, "rb") as f_in, open(nc_path, "wb") as f_out:
        f_out.write(f_in.read())
    return nc_path


def load_radar_nc_gz(source_gz_path: str):
    nc_path = gunzip_to_temp(source_gz_path)
    try:
        radar = pyart.io.read(nc_path)
        return radar
    finally:
        if os.path.exists(nc_path):
            os.remove(nc_path)


def extract_fields_summary(radar, output_grid_nc: str | None = None):
    fields = list(radar.fields.keys())
    sweeps = radar.nsweeps
    gates = radar.ngates

    summary = {
        "instrument": radar.metadata.get("instrument_name", "1399BOG"),
        "sweeps": sweeps,
        "rays": radar.nrays,
        "gates": gates,
        "fields": fields,
    }

    if output_grid_nc:
        # Ejemplo de grilla cartesiana básica para extracción/exportación
        grid = pyart.map.grid_from_radars(
            (radar,),
            grid_shape=(1, 201, 201),
            grid_limits=((0.0, 500.0), (-100000.0, 100000.0), (-100000.0, 100000.0)),
            fields=fields[:1] if fields else None,
        )
        grid.to_nc(output_grid_nc)

    return summary


if __name__ == "__main__":
    local_gz = "1399BOG-20261107-233419-PPIVol-0230.nc.gz"
    radar = load_radar_nc_gz(local_gz)
    info = extract_fields_summary(radar, output_grid_nc="1399BOG_grid_sample.nc")
    print(info)****
