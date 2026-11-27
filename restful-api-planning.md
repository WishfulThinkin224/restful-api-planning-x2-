# RESTful API Planning: Weather Dashboard

## 1. API Selection

For this project, I will use the **Open-Meteo Weather Forecast API**. Open-Meteo is listed in the Public APIs GitHub repository under the Weather category. It provides current conditions and forecast information in JSON format. It is suitable for this assignment because it does not require an API key for non-commercial use, supports standard HTTPS requests, and allows a client application to retrieve useful data for a selected geographic location.

The main public resource is a weather forecast for a set of geographic coordinates. The client will request data for a location using latitude and longitude. This follows REST principles because the forecast is treated as a resource identified by a URL, the client uses the standard HTTP GET method to retrieve it, and each request contains the information needed to process it. The service is stateless: the server does not need to remember a previous client request in order to answer the next one.

The project will use the API's forecast endpoint:

`https://api.open-meteo.com/v1/forecast`

Example request:

`https://api.open-meteo.com/v1/forecast?latitude=34.0007&longitude=-81.0348&current=temperature_2m,relative_humidity_2m,wind_speed_10m&hourly=temperature_2m,precipitation_probability&forecast_days=1`

The coordinates in this example represent a sample location in South Carolina. The user will be able to enter a different location's coordinates through the form.

## 2. Endpoint Mapping

The design separates the external weather resource from the application's own backend resource.

| Resource / Endpoint | HTTP method | Purpose | Request data | Response |
|---|---|---|---|---|
| `https://api.open-meteo.com/v1/forecast` | GET | Retrieve current and forecast weather for the selected coordinates | Query parameters: `latitude`, `longitude`, `current`, `hourly`, and `forecast_days` | JSON containing location metadata, current weather values, units, and forecast arrays |
| `/api/weather-request` (our Flask backend) | POST | Accept and validate a user's saved weather lookup request | JSON containing `location_name`, `latitude`, `longitude`, and `forecast_days` | JSON confirmation containing the accepted request or a validation error |
| `/api/weather-requests` (optional future backend route) | GET | Retrieve previously saved lookup requests, if persistence is added later | No body; optional query filters | JSON list of saved requests |

The external Open-Meteo endpoint is read-only for this project, so the client will use GET to retrieve weather data. The POST endpoint belongs to the planned Python backend; it is not an endpoint provided by Open-Meteo. It will accept the user's form submission so the backend can validate or save the lookup request. The optional backend GET route is a future enhancement and is not required for the first version.

The design uses resource-oriented URLs and standard HTTP methods. GET requests retrieve representations without changing server data. POST submits a new request representation to the backend. Requests are stateless because each call includes its own query parameters or JSON body rather than depending on server-side conversation state. Appropriate status codes will be used: 200 for successful retrieval or acceptance, 400 for invalid user input, and 500 or a suitable gateway error if an unexpected server-side failure occurs.

## 3. Data Flow Diagram (Textual)

1. The user opens the weather dashboard in a browser and enters a location name, latitude, and longitude in the form.
2. The browser validates the form locally. If required values are missing or coordinates are outside their allowed ranges, the page displays an inline validation message and does not send a request.
3. When the user selects **Get Weather**, JavaScript sets the interface to a loading state and sends an asynchronous `fetch()` GET request to the Open-Meteo forecast endpoint. The URL includes the latitude, longitude, requested current variables, hourly variables, and forecast period.
4. The request includes an `Accept: application/json` header. The client awaits the response, checks `response.ok`, and parses the response with `response.json()`.
5. If the request succeeds, JavaScript reads the current weather object and the hourly arrays from the JSON response. It maps the values into readable cards and a forecast table.
6. The UI updates with the location's current temperature, humidity, wind speed, and hourly temperature and precipitation probability. A timestamp and units are displayed so the data is understandable.
7. If the user chooses to save the lookup, JavaScript converts the validated form values into a JSON object and sends it with a POST request to the planned Flask endpoint `/api/weather-request`.
8. The Flask backend validates the JSON fields and returns a JSON success or error response. The browser displays a confirmation or a useful error message.

**Loading and error behavior:** While the GET request is pending, the page will show a loading message or spinner and disable the submit button to reduce duplicate requests. If the network is unavailable, the response is not successful, or the returned JSON is invalid, the page will show a clear error message and keep the form available so the user can try again. The loading indicator will be cleared in a `finally` block so it disappears after either success or failure.

**Dynamic rendering:** The current conditions will be rendered in summary cards. Hourly forecast data will be rendered as table rows by using the matching index from the `time`, `temperature_2m`, and `precipitation_probability` arrays. The UI will create elements from the returned data rather than hard-coding forecast values.

**Conditional styling:** JavaScript will assign CSS classes based on data values. For example, precipitation probability at or above 60% will receive a `high-rain-chance` class, values from 30% through 59% will receive a `medium-rain-chance` class, and values below 30% will receive a `low-rain-chance` class. Temperature cards may also receive `cold`, `moderate`, or `hot` classes based on documented thresholds. These classes will change the visual emphasis but will not alter the original API data.

## 4. Form Handling

The page will include the following form controls:

| Field | Control type | Validation |
|---|---|---|
| Location name | Text input | Required; trim leading/trailing spaces; 2–60 characters |
| Latitude | Number input | Required; numeric value from -90 to 90 |
| Longitude | Number input | Required; numeric value from -180 to 180 |
| Forecast days | Select menu | Required; allowed values will be 1, 3, or 7 |

The client will validate values before making either request. It will check that the location name is not blank, that latitude and longitude are valid numbers within their geographic ranges, and that the forecast-days value is one of the permitted options. It will display a specific message beside an invalid field. HTML validation attributes such as `required`, `min`, `max`, and `maxlength` will be used along with JavaScript checks.

After validation, the form values will be converted into a JSON object for the Flask backend. The numeric fields will be converted from input strings to numbers before serialization.

Example POST JSON payload:

```json
{
  "location_name": "Columbia",
  "latitude": 34.0007,
  "longitude": -81.0348,
  "forecast_days": 1
}
```

The client will send the payload using `fetch('/api/weather-request', { method: 'POST', headers: { 'Content-Type': 'application/json', 'Accept': 'application/json' }, body: JSON.stringify(payload) })`. The Flask backend contract will require all four fields, validate their types and ranges, and return JSON. A successful response could include `{"message": "Weather request saved.", "request": {...}}`; invalid data will return an error message with HTTP 400. The backend is part of the planned design only and does not need to be implemented for this assignment.

## 5. Technology Stack

- **HTML5:** Page structure, form controls, weather summary cards, and forecast table.
- **CSS3:** Responsive layout, loading indicator, error messages, and conditional weather classes.
- **JavaScript (Fetch API):** Asynchronous GET and POST requests, JSON parsing, form validation, and dynamic DOM rendering.
- **Open-Meteo Weather Forecast API:** External public source of weather data.
- **Python and Flask:** Planned backend endpoint for accepting the submitted JSON request.
- **pytest and Flask test client:** Planned tests for backend request validation and JSON responses.
- **Browser Developer Tools:** Inspect network requests, HTTP status codes, JSON responses, and JavaScript errors.
- **Git and GitHub:** Version control, project documentation, and repository submission.
- **Visual Studio Code:** Development environment.

## 6. Implementation Steps

1. **Set up the project:** Create a new project folder and GitHub repository named `restful-api-planning`. Add the Markdown planning document. Prepare basic HTML, CSS, and JavaScript files for the future client.
2. **Build the page structure:** Create the weather dashboard layout, location form, current-weather area, forecast table, loading indicator, and error-message area.
3. **Implement the Fetch GET request:** Build the Open-Meteo request URL from the validated coordinates. Use `fetch()` with an HTTP GET request and an `Accept: application/json` header. Check the response status and parse the JSON.
4. **Add loading and error states:** Display a loading indicator while waiting. Handle network errors, unsuccessful HTTP responses, and unexpected response structures. Always clear the loading state when the request finishes.
5. **Render dynamic lists and tables:** Map current conditions to summary cards and map hourly forecast arrays to table rows. Include the time and units with each value.
6. **Add form controls and validation:** Validate the location name, latitude, longitude, and forecast-days selection. Prevent invalid submissions and display helpful field-level messages.
7. **Plan backend integration:** Convert valid form values into a JSON payload and POST it to `/api/weather-request`. Document the expected Flask response and error contract.
8. **Integrate conditional styling:** Apply CSS classes based on precipitation probability and temperature thresholds. Confirm that styling updates when different API data is returned.
9. **Test the client:** Use browser Developer Tools to verify the GET URL, request headers, JSON response, loading behavior, error handling, and rendered output. Test valid and invalid form values. Use a mocked response or controlled test data to check conditional styling.
10. **Final review and documentation:** Check the project against the assignment requirements, proofread the planning document, verify that the GitHub repository is public and contains the Markdown file, and copy the repository URL into the assignment submission box.

## 7. REST Principles and Interoperability Summary

This design supports interoperability by defining how the browser, public weather service, and planned Python backend exchange data. Each resource is identified by a URL, the client uses standard HTTP methods according to the action being performed, and JSON provides a consistent data format. Stateless requests make each interaction independent and easier to test. Clear request fields, response structures, and HTTP status codes establish an understandable contract between systems.

The project also demonstrates the organizational layer of interoperability because it documents which system is responsible for each task, what information is exchanged, and how each system responds. The browser retrieves weather information from Open-Meteo, while the Flask backend is responsible for validating and accepting the user's submitted lookup request.

## References

Open-Meteo. (n.d.). *Weather forecast API*. https://open-meteo.com/en/docs

public-apis. (n.d.). *Public APIs*. GitHub. https://github.com/public-apis/public-apis
