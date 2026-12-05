# Electric Taxi Routing

Simulation and optimization of a dynamic **electric taxi service**, built in Python as an IT study project (Bachelor, Business Informatics) at the University of Hildesheim.

Customers request rides throughout the day. The system decides **which electric taxi serves which request** and **when a taxi has to go charging** – taking limited battery range, charging stations and real driving distances into account.

<!-- Screenshot: add an image of the GUI here, e.g. docs/screenshot.png -->
<!-- ![GUI screenshot](docs/screenshot.png) -->

## Features

- **Desktop GUI** (CustomTkinter): choose pickup and destination, order a taxi, see the live status of the fleet (driving / charging / available) and a countdown for each ride.
- **Assignment algorithm**: selects the nearest available taxi that can complete the ride and still keep a safety battery reserve.
- **Battery model**: energy consumption in kWh/km based on a real vehicle (VW ID.3 Pro, 59 kWh).
- **Charging strategy**: background thread that charges taxis periodically and releases them at 80 % state of charge.
- **Real distances and travel times** via the Google Distance Matrix API.

## How it works

### 1. Assigning a taxi to a request

1. Only taxis with status `available` are considered.
2. Taxis further than **10 km** away from the customer are skipped.
3. For each remaining taxi the total trip is calculated: *taxi → customer → destination*.
4. The battery check calculates the required charge (≈ 0.27 % per km: 0.16 kWh/km ÷ 59 kWh). A taxi is only suitable if **more than 15 %** battery is left after the trip (enough to reach a charger).
5. From all suitable taxis, the one with the **shortest approach to the customer** is selected.

### 2. Charging

- A daemon thread runs every 180 seconds.
- Taxis with status `charging` are charged with 10 kW (≈ 0.85 % per cycle).
- At **80 %** the taxi becomes `available` again.

## Project structure

| File | Purpose |
| --- | --- |
| `main_gui.py` | GUI and entry point |
| `Utility.py` | Assignment algorithm, battery check, distance calculation (Google API), nearest charger |
| `Charger.py` | Periodic charging strategy (background thread) |
| `TaxiDb.py` | Taxi fleet, locations and charging stations (in-memory data) |

## Tech stack

- Python 3.9+
- [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) for the GUI
- `requests` + Google Distance Matrix API
- `threading` for the background charging process

## Getting started

```bash
git clone https://github.com/Hossamobi92/Electric_Taxi_Routing.git
cd Electric_Taxi_Routing
pip install -r requirements.txt
```

The distance calculation needs your own **Google Maps API key** (Distance Matrix API enabled). Set it as an environment variable – never commit the key to the repository:

```bash
# Linux / macOS
export GOOGLE_MAPS_API_KEY="your-key"
# Windows (PowerShell)
$env:GOOGLE_MAPS_API_KEY="your-key"
```

Start the application:

```bash
python main_gui.py
```

## Test scenarios

**Scenario 1 – charging**
Taxi 3 starts with status `charging`, taxi 1 with `driving` (hard-coded for testing). After 180 seconds taxi 3 reaches 80 %, turns green and becomes `available`.

**Scenario 2 – nearest suitable taxi**
Pickup location 2, destination 1. Available taxis: 2, 4, 5. Taxi 5 is selected because it is the nearest one with enough battery. Taxi 4 is rejected: with 16 % battery it could not keep the minimum reserve.

**Scenario 3 – nearest taxi**
Pickup location 4, destination 1. Taxi 4 is selected because it is the nearest one with enough battery for the trip.

## Possible extensions

- Time windows for pickups and rejection of requests that cannot be served in time
- Smarter charging (non-linear charging curve, capacity limits of charging stations)
- Comparison of several assignment strategies by waiting time, distance and number of served customers

## Author

**Mohamed Hossam Obideen** – B.Sc. Business Informatics, University of Hildesheim
[GitHub](https://github.com/Hossamobi92)

## License

MIT – see [LICENSE](LICENSE).
