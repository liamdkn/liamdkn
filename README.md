# Liam Durkan

Software developer moving into smart buildings and IoT. BSc (Hons) Software
Development (2:1, SETU Carlow), now studying Human Centred AI Technologies
at TU Dublin (expected May 2027, part-time — available to start full-time
work now). Two years in construction/FIFO in Australia sit between the
degree and now — I like systems that have to work in the physical world,
not just on a screen.

## What I'm building

- **FUSS** — a family care scheduling system, live since September 2026 and
  in daily use by five family members (~20-table PostgreSQL model,
  row-level security, AES-256-GCM, ~70 CI tests, automated weekly data
  pipeline). Built AI-assisted with Claude Code; I scoped, directed,
  tested and shipped it. [Live demo](https://fuss-demo.vercel.app)
  (public demo with fictional data that resets nightly — the live system
  itself is private to my family).
- **Final-year roster generation** — first-class project and Sun Life
  Academic Awards finalist: a Flask API and genetic algorithm generating
  staff rosters. [SETU showcase](https://showcase.itcarlow.ie/C00264405/) ·
  [FYP_EmployeeScheduling](https://github.com/liamdkn/FYP_EmployeeScheduling)
- **1Fit** — native iOS fitness app running a closed-loop estimation model:
  Bluetooth smart-scale weigh-ins feed an EWMA trend, energy expenditure
  is estimated from 21 days of data and targets auto-adjust. Built
  AI-assisted with Claude Code. [fitness_application](https://github.com/liamdkn/fitness_application)
- **Home Assistant across three family homes** — around 80 devices in
  total (about 45 at my parents', ~30 at my uncle's, cameras and a
  thermostat at my grandparents') covering heating, lighting,
  AI-detection cameras and energy monitoring. Control logic is
  presence-based: the house is not heated or lit when nobody is home
  (with a low-temperature safeguard), and hot water heats to target
  temperature rather than on a fixed timer. Buildings that respond to
  actual occupancy and demand, not to a schedule. Next build: a DIY
  mmWave presence sensor (HLK-LD2410C + ESP32 + ESPHome, 3D-printed
  enclosure), currently prototyping.
- **LiDAR digital twins** — scanned my family home and a house I've gone
  sale-agreed on (Polycam, iPhone Pro) to plan socket and data-point
  layouts ahead of trades arriving. The sale-agreed house is a BER G
  property; its retrofit (heat pump, solar, smart controls, targeting
  BER B) is at planning stage.
- **Making** — 3D-printed face shields with lamination-sheet visors,
  produced in batches for nurses during COVID-19; hands-on robotics with
  a Waveshare UGV rover.

## Interests

Smart buildings · IoT sensing · building operational data · human-centred AI
