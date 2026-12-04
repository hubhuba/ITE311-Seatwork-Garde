# ITE311-Seatwork-Garde
# ITE 311 – API Integration Seatwork

This repository contains the exported Postman collection (`ITE311-Seatwork-Balane.postman_collection.json`) and written answers for the **ITE 311 Integration Technologies** seatwork on REST APIs, request chaining with Postman variables, and HTTP error debugging.

---

## PART A: Combine Two Systems

- **Source 1 (`GET /users/1`):** Leanne Graham (Gwenborough) — `lat: -37.3159`, `lng: 81.1496`
- **Combined Output:**
  > "Leanne Graham from Gwenborough: current temperature is **[insert your Part A temperature]** °C."
- **Location & Test Data Analysis:**
  - **Actual Location:** The coordinates `-37.3159, 81.1496` point to the middle of the **Southern Indian Ocean** (hundreds of kilometers south of Madagascar and Mauritius, nowhere near land).
  - **Takeaway on Test Data:** Placeholder/mock APIs generate synthetic values that are structurally valid (proper data types and coordinate formatting) for testing software integrations, even though the data is completely fictional and does not correspond to real-world locations.

---

## PART B: Automated Request Chaining with Collection Variables

- **Post-response Script (`users` request):**
  ```javascript
  const geo = pm.response.json().address.geo;
  pm.collectionVariables.set("lat", geo.lat);
  pm.collectionVariables.set("lng", geo.lng);
