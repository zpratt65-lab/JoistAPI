# JoistAPI

A lightweight REST API backend for steel joist selection and load calculation, built with **Free Pascal** and the **Horse** HTTP framework. Designed to support structural engineering workflows based on SJI (Steel Joist Institute) standards.

---

## Overview

JoistAPI accepts structural input parameters (span, loads, spacing, joist series) and returns a recommended joist designation along with key engineering outputs. It supports both **ASD** (Allowable Stress Design) and **LRFD** (Load and Resistance Factor Design) methodologies.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Free Pascal (Delphi mode) |
| HTTP Framework | [Horse](https://github.com/HashLoad/horse) |
| JSON Handling | `fpjson` / `jsonparser` |
| CORS | `Horse.CORS` |
| Deployment | Render (`https://joisttool.onrender.com`) |

---

## Getting Started

### Prerequisites

- [Free Pascal Compiler (FPC)](https://www.freepascal.org/) ≥ 3.2
- [Horse](https://github.com/HashLoad/horse) and `Horse.CORS` units installed
- `fpjson` and `jsonparser` (included with FPC)

### Build

```bash
fpc JoistAPI.pas
```

### Run

```bash
./JoistAPI
```

The server will start on **port 9000**.

---

## Configuration

The API uses an environment variable for authentication:

| Variable | Description | Default |
|----------|-------------|---------|
| `API_KEY` | API key required on all requests | `dev-key-change-in-production` |

> ⚠️ **Important:** Set a strong `API_KEY` in production. The default value is insecure.

---

## API Reference

### `POST /calculate-joist`

Calculates a recommended steel joist based on input loads and geometry.

#### Authentication

All requests require a valid API key in the request header:

```
X-API-Key: <your-api-key>
```

Returns `401 Unauthorized` if the key is missing or incorrect.

#### Request Body

```json
{
  "joist_series": "K",
  "design_methodology": "ASD",
  "span": 20.0,
  "dead_load": 20.0,
  "live_load": 40.0,
  "joist_spacing": 5.0
}
```

| Field | Type | Description |
|-------|------|-------------|
| `joist_series` | string | Joist series (e.g. `K`, `LH`, `DLH`) |
| `design_methodology` | string | `ASD` or `LRFD` |
| `span` | float | Joist span in feet |
| `dead_load` | float | Dead load in psf |
| `live_load` | float | Live load in psf |
| `joist_spacing` | float | Joist spacing in feet |

#### Response Body

```json
{
  "joist_designation": "16K3",
  "joist_self_weight": 6.5,
  "bridging_rows_required": 3,
  "min_bearing_seat_depth": 2.5,
  "total_safe_load": 350.0
}
```

| Field | Type | Description |
|-------|------|-------------|
| `joist_designation` | string | Selected joist designation (e.g. `12K1`, `16K3`) |
| `joist_self_weight` | float | Joist self-weight in PLF |
| `bridging_rows_required` | integer | Number of bridging rows required |
| `min_bearing_seat_depth` | float | Minimum bearing seat depth in inches |
| `total_safe_load` | float | Total safe load capacity in PLF |

---

## Load Calculation Logic

**ASD (Total Design Load in PLF):**
```
TotalDesignLoad = (DeadLoad + LiveLoad) × Spacing
```

**LRFD (Factored Load in PLF):**
```
TotalDesignLoad = (1.2 × DeadLoad) + (1.6 × LiveLoad) × Spacing
```

Joist selection is based on the computed total design load threshold.

---

## Deployment

The API is deployed on [Render](https://render.com) and accessible at:

```
https://joisttool.onrender.com
```

---

## Security Notes

- Always set a secure `API_KEY` via environment variable before deploying to production.
- CORS is enabled globally via `Horse.CORS` — restrict allowed origins for production use.

---

## License

MIT