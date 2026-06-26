[Advanced_Route_Cost_Model-README.md](https://github.com/user-attachments/files/29381192/Advanced_Route_Cost_Model-README.md)
# Advanced Route Cost Model

A browser-based route comparison tool for evaluating the true AED cost of two candidate routes — beyond distance alone. Built for fleet operators, logistics planners, and consultants who need a defensible, component-level cost breakdown when recommending one route over another.

No installation. No login. No internet dependency. Runs entirely client-side as a single HTML file.

---

## Why This Tool Exists

Route selection is rarely just "which one is shorter." A shorter route through heavy traffic, poor road conditions, or multiple toll gates can cost more overall than a longer route on a clean highway. This tool prices both options across four cost components plus tolls, so the recommendation is based on total cost — not distance.

---

## Core Capabilities

**Multi-Factor Cost Engine**
Each route is priced across four independently adjustable components:
- **Fuel Cost** — distance × consumption × fuel price × traffic factor
- **Driving Cost** — distance × wear cost base × driving factor
- **Human Impact Cost** — distance × fatigue/time-exposure factor
- **Safety Cost** — distance × route risk factor

**Salik Toll Integration**
Up to 5 toll gates per route, summed directly into the total — independent of the adjustment factors above.

**Official UAE Fuel Rate Reference**
One-tap loading of the current month's official pump prices (E-Plus 91, Special 95, Super 98, Diesel) as published by the UAE Fuel Price Committee. This is a reference panel, not a live market feed — UAE retail fuel prices are fixed monthly by regulation, not floating, so the tool reflects that accurately rather than simulating a ticker that wouldn't exist in practice.

**Decision Output with Component-Level Reasoning**
The recommendation doesn't just state which route is cheaper — it ranks the actual cost drivers behind the result (fuel, wear, human, safety, tolls) so the "why" is auditable, not a black box.

**Built-In Reference & Methodology Tab**
A second tab documents the calculation model, typical Wear Cost Base ranges for UAE fleets, and suggested numeric ranges with real-world triggers for the Traffic, Driving, Human, and Safety factors — so the inputs are grounded in judgement criteria, not guesswork.

**Mobile-Ready**
Fully responsive layout — usable on a phone during a site visit or a desktop during route planning, with no loss of functionality.

---

## Tech Stack

- Pure HTML5 / CSS3 / vanilla JavaScript
- Zero frameworks, zero build tools, zero dependencies
- Single self-contained file — works offline, identical rendering across Chrome, Edge, and Firefox

---

## Usage

1. Open `Advanced_Route_Cost_Model.html` in any modern browser.
2. Set global parameters: fuel consumption (L/km), fuel price (or select an official rate), and wear cost base (AED/km).
3. For each route, enter distance, Salik toll charges, and the four adjustment factors.
4. Read the Decision Output and the cost-driver breakdown before finalising a route recommendation.
5. Refer to the **Reference & How to Use** tab for guidance on setting factor values and the cost model's basis.

---

## Calculation Model

```
Fuel Cost     = Distance × Fuel Consumption × Fuel Price × Traffic Factor
Driving Cost  = Distance × Wear Cost Base × Driving Factor
Human Cost    = Distance × 0.05 × Human Factor
Safety Cost   = Distance × 0.03 × Safety Factor
Total Cost    = Fuel + Driving + Human + Safety + Salik Tolls
```

Adjustment factors default to 1.0 (no adjustment). See the in-app Reference tab for suggested ranges based on traffic conditions, road quality, driver workload, and route risk profile.

---

## License

Free to use, modify, and distribute. Attribution appreciated but not required.

## Feedback

Feature gaps, calculation methodology suggestions, or UAE-specific compliance references you'd like to see incorporated are welcome via Issues.
