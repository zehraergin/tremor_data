# Tremor Data Dashboard

A browser-based dashboard for exploring recorded motion-sensor data from a tremor-monitoring project. Built with HTML, CSS, JavaScript, and Chart.js, it presents gyroscope, accelerometer, orientation, and tremor-strength measurements together.

## Features

- Four line-chart panels for gyroscope readings, acceleration, tremor RMS, and pitch/roll/yaw.
- Automatic loading of the included `tremor_log.csv` recording.
- Separate colored traces for the three motion axes.
- A compact view showing the most recent 50 samples from the loaded recording.

## How it works

`index.html` fetches the CSV file, skips a recognized header, parses numeric values, and populates the Chart.js datasets. Rows with missing columns or invalid numeric readings are skipped. The tremor-strength chart uses the RMS values already stored in the CSV. This version displays a saved recording; it does not connect to a Bluetooth device.

## Run locally

Clone or download this repository, then serve its folder with a local HTTP server:

```bash
git clone https://github.com/zehraergin/tremor_data.git
cd tremor_data
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser. Serving over HTTP allows the page to fetch the CSV. Internet access is needed to load Chart.js from its CDN.

## Data format

Keep `tremor_log.csv` beside `index.html`. Each row is expected to contain these 11 fields in order:

```text
ms_since_boot,yaw,pitch,roll,ax,ay,az,gx,gy,gz,tremorRMS
```

The time column is read as part of the record format; the current charts show sample order rather than a labeled time axis. To visualize another recording, replace the CSV while preserving the column order.

## Repository contents

- `index.html`: dashboard layout, styling, CSV parsing, and chart updates.
- `tremor_log.csv`: the motion recording loaded by the dashboard.

## Project scope

This repository contains the data-visualization component of the project. Device firmware and wireless data collection are separate from the browser dashboard.
