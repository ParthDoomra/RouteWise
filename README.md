# RouteWise

Fleet and delivery route optimization system with a hand-built routing engine.

Enter delivery orders and RouteWise plans a short route for every vehicle. It tracks vehicles on a live map and opens maintenance tickets from mileage. Each customer gets a private tracking link and an AI-written message when a delivery runs late. The routing itself is plain Python written from scratch: Haversine distance, Nearest Neighbor and 2-opt. No external solver is used.

## Screenshots

### 1. Landing page
An interactive 3D globe and a clear pitch: deterministic 2-opt routing plus AI delay messages. Managers and drivers sign in from here. Customers never sign in.

![Landing page](<img width="1920" height="1080" alt="Screenshot (503)" src="https://github.com/user-attachments/assets/a0fbe08f-7cbe-4757-be5e-22889b36dcf7" />
)

### 2. Operations dashboard
Live fleet radar and active deliveries and a feed of recent customer notifications. Each notification is tagged as a template message or an AI-generated one, and sending is marked as simulated.

![Dashboard](<img width="1920" height="1080" alt="Screenshot (504)" src="https://github.com/user-attachments/assets/602a59f9-ec9e-4a00-b290-b6db1e4de0c6" />
)

### 3. Live dispatch map
Every vehicle on a map with status filters and search. The demo control starts the GPS simulator and the inspector shows the selected vehicle with its driver and capacity and position.

![Live map](<img width="1920" height="1080" alt="Screenshot (505)" src="https://github.com/user-attachments/assets/f8b7b5a4-b895-4e5b-8606-4721f29e4aa4" />
)

### 4. Orders and delivery manifest
Each order has a readable order code and a private tracking link. Pending orders are the input to the route planner.

![Orders](<img width="1920" height="1080" alt="Screenshot (506)" src="https://github.com/user-attachments/assets/ec8c52da-1cf4-4a8d-948f-b6cfbff50cb9" />
)

### 5. Fleet and vehicles
The vehicle roster with driver and payload capacity and live position and odometer. A second tab shows the maintenance and service bay.

![Vehicles](<img width="1920" height="1080" alt="Screenshot (507)" src="https://github.com/user-attachments/assets/7afbe9b6-0c8e-4e6a-9343-3635f54584c2" />
)

### 6. Analytics
On-time rate and cost per delivery and load utilization and the split between template and AI messages. A daily trend and the average turnaround per vehicle sit below. The badge shows that demo history is included.

![Analytics](<img width="1920" height="1080" alt="Screenshot (508)" src="https://github.com/user-attachments/assets/b61f2ebb-0b9e-40a3-8a60-c201f5f04036" />
)

### 7. Routing demo on real orders
`demo_db_routing.py` takes the pending orders from the database and runs Nearest Neighbor and then 2-opt. It does this in both straight-line and road mode and prints the stops leg by leg.

![Routing demo](<img width="1920" height="1080" alt="Screenshot (502)" src="https://github.com/user-attachments/assets/dc0fc2ee-d611-41da-9a65-d10e8bb18aa6" />
)

> **Note on the numbers:** The on-time rate in the analytics screenshot includes labelled demo history (added by `seed_history.py`) because a new system has no delivery history yet. Demo rows are flagged in the database and a switch removes them. Cost per delivery is an estimate from distance only at a configured rate per km. GPS and SMS are simulated. Road distances come from the public OSRM service. If it is unreachable the system falls back to straight-line distance and says so.

## Results

Eight real stops around Zirakpur and Chandigarh with the depot in Zirakpur (`backend/demo_routing.py`):

| Measure | Straight-line | Road (OSRM) |
|---|---:|---:|
| Nearest Neighbor | 69.58 km | 89.42 km |
| After 2-opt | 61.01 km | 86.86 km |
| Distance saved | 8.57 km | 2.56 km |
| Improvement | 12.31% | 2.86% |

Speed on random stops in the same region (average of 10 trials and straight-line distance):

| Stops | Runtime | Average improvement |
|---:|---:|---:|
| 10 | 0.056 ms | 10.41% |
| 20 | 0.259 ms | 13.78% |
| 50 | 2.220 ms | 13.49% |

These are results on our own test sets and not a general guarantee. 2-opt is a heuristic so it gives a good route and not a proven best route.

## MVP Scope

**Core modules (about 80% automation):**

- **Routing Engine** - Haversine distance and Nearest Neighbor and 2-opt (hand-written, standard library only)
- **Distance Provider** - Road distances from OSRM with an automatic Haversine fallback
- **Vehicle Simulator** - Simulated GPS that moves vehicles along their planned route
- **Maintenance Scheduler** - Opens a ticket when mileage since the last service reaches the interval
- **Delay Detector and Notification Engine** - Flags late stops and sends tracking and status messages
- **Analytics Engine** - On-time rate and cost per delivery and load utilization

**AI (about 20%):**

- **Delay Message** - Claude writes one short message from the delay reason and the delay length and the area name only. No customer name or phone or address or order code is ever sent. If the API is unavailable a template message is used.

**Architecture:**

- Backend: FastAPI (Python 3.12)
- Frontend: React + TypeScript + Vite
- Database: PostgreSQL with SQLAlchemy
- Maps: Leaflet and OpenStreetMap
- AI Layer: Claude API (delay message only)
- Communication: REST API endpoints

**Users:** Fleet Manager (full dashboard) and Delivery Driver (own route only) sign in. Customers use a private tracking link and never sign in.

## Setup Instructions

Commands are for Windows PowerShell and run from the project root.

### 1. Clone the repo

```powershell
git clone https://github.com/ParthDoomra/RouteWise.git
cd RouteWise
```

### 2. Create the database

```powershell
psql -U postgres -c "CREATE DATABASE routewise;"
```

### 3. Set up the backend

```powershell
cd backend
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
cd ..
```

Create a `.env` file inside `backend/` (see `backend/.env.example`):

```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/routewise
JWT_SECRET=use-a-long-random-string
ANTHROPIC_API_KEY=
```

`JWT_SECRET` must be a real random string. The backend refuses to start with a missing or placeholder secret. `ANTHROPIC_API_KEY` is optional. Without it delay messages use the template fallback. The depot location and the simulator and the thresholds are set in `backend/app/config.py`. The depot defaults to Bengaluru so change it to match your orders.

Never commit `backend/.env`. It is listed in `.gitignore`.

### 4. Seed the database

Each script is safe to run twice.

```powershell
.\backend\venv\Scripts\python backend\seed.py
.\backend\venv\Scripts\python backend\seed_history.py
.\backend\venv\Scripts\python backend\seed_test_orders.py
```

`seed.py` adds the base vehicles and drivers and orders. `seed_history.py` adds about two weeks of labelled demo history for analytics. `seed_test_orders.py` adds nine pending Chandigarh orders for route planning.

### 5. Set up the frontend

```powershell
cd frontend
npm install
```

Create `frontend/.env` and point it at the backend:

```
VITE_API_URL=http://127.0.0.1:8000
```

### 6. Run both servers

Terminal 1 - backend (from the project root):

```powershell
.\backend\venv\Scripts\python -m uvicorn app.main:app --reload --app-dir backend
```

Terminal 2 - frontend:

```powershell
cd frontend
npm run dev
```

### 7. Test it

Open http://localhost:5173 and sign in as the manager:

| Role | Login | Secret |
|---|---|---|
| Manager | `manager@routewise.com` | `manager123` |
| Driver (Rahul Sharma) | `9845011223` | PIN `1024` |

These come from the seed script and are for local demos only.

Then try this:

1. Open **Route Detail** and pick an available vehicle.
2. Select the pending orders and press **Optimize**.
3. You should see the stops numbered in visit order and the km per leg and the saving over Nearest Neighbor and the distance source.
4. Open an order's tracking link in a private window. It works with no login.

If you see a route with a distance source of `osrm` you are set up correctly. The API docs are at http://127.0.0.1:8000/docs and a health check is at http://127.0.0.1:8000/health.

To run the algorithm demos and the tests:

```powershell
.\backend\venv\Scripts\python backend\demo_routing.py
.\backend\venv\Scripts\python backend\demo_db_routing.py
.\backend\venv\Scripts\python -m pytest backend\tests
```

79 tests pass and none of them make a real network call.

## Limitations

- GPS and SMS are simulated. No real device or message is involved.
- The manager chooses the vehicle and the orders. Automatic assignment is not built. Capacity is checked but time windows are not modelled.
- The AI path is covered by mocked tests. Live output depends on your API key.
- The public OSRM service needs internet and has usage limits.

Planned next: automatic order assignment and time windows and real GPS and SMS.

## Project Structure

```
RouteWise/
├── backend/
│   ├── app/
│   │   ├── algorithms/       # haversine and nearest neighbor and 2-opt and optimizer
│   │   ├── models/           # SQLAlchemy models
│   │   ├── routers/          # API endpoints (auth and orders and routes and driver and tracking)
│   │   ├── schemas/          # Pydantic request and response schemas
│   │   ├── services/         # distance provider and simulator and auth and analytics and AI message
│   │   ├── config.py         # settings
│   │   ├── database.py
│   │   └── main.py
│   ├── tests/                # 79 automated tests
│   ├── demo_routing.py       # algorithm demo on fixed Zirakpur stops
│   ├── demo_db_routing.py    # read-only demo on orders from the database
│   ├── seed.py
│   ├── seed_history.py
│   ├── seed_test_orders.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/                 # React + TypeScript + Vite
├── docs/
│   └── screenshots/          # README screenshots
├── 01-Product-Requirements-Document.md
├── 02-Technical-Architecture-Document.md
├── 03-Security-and-Access-Document.md
├── 04-Frontend-Specification.md
├── 05-Feature-Ticket-List.md
└── README.md
```<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/269a8eb1-c300-4378-a0e9-0a052266eb79" />
