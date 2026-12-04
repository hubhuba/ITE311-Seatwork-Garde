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


## PART C: Fix the broken requests

1. GET https://jsonplaceholder.typicode.com/user/1
- Status Code: 404 Not Found
- What's Wrong: The endpoint path is misspelled as singular "/user/1" instead of plural "/users/1".
- How I Fixed It: Changed the URL to GET https://jsonplaceholder.typicode.com/users/1

2. GET https://api.open-meteo.com/v1/forecast?latitude=14.5995&current=temperature_2m
- Status Code: 400 Bad Request
- What's Wrong: The required "longitude" query parameter is missing from the URL.
- How I Fixed It: Added "&longitude=120.9842" to the URL:
  GET https://api.open-meteo.com/v1/forecast?latitude=14.5995&longitude=120.9842&current=temperature_2m

3. GET https://api.open-meteo.com/v1/forecast?latitude=14.5995&longitude=120.9842&current=temperature_3m
- Status Code: 400 Bad Request
- What's Wrong: Invalid weather parameter name ("temperature_3m" does not exist; air temperature is measured at 2 meters).
- How I Fixed It: Changed "temperature_3m" to "temperature_2m":
  GET https://api.open-meteo.com/v1/forecast?latitude=14.5995&longitude=120.9842&current=temperature_2m

4. DELETE https://jsonplaceholder.typicode.com/posts
- Status Code: 404 Not Found
- What's Wrong: DELETE requires a specific post ID in the URL path; you cannot delete the entire "/posts" root collection.
- How I Fixed It: Appended a post ID (/1) to the URL:
  DELETE https://jsonplaceholder.typicode.com/posts/1

5. POST https://jsonplaceholder.typicode.com/posts (Body: raw, Type: Text)
- Status Code: 201 Created (Silent payload failure)
- What's Wrong: Because the Body type was set to "Text" (Content-Type: text/plain), the server ignored the JSON data and only returned {"id": 101} without saving "title" or "userId".
- How I Fixed It: Changed the Body raw format dropdown from "Text" to "JSON" (Content-Type: application/json) and resent it so the response echoes back "title": "ITE 311", "userId": 1, and "id": 101.
