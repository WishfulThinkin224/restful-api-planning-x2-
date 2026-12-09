# MCP Server Planning for the Open-Meteo RESTful Weather Application

## 1. Project Overview and Purpose

This plan extends my Module 4 RESTful API planning project, which uses the Open-Meteo Weather Forecast API. The goal is to design a Model Context Protocol (MCP) server that acts as a standardized bridge between an AI client (the LLM application) and the weather application's REST services.

The MCP server will not give the AI direct database access or unrestricted network access. Instead, it will expose a small set of clearly named tools, resources, and prompts. The server will validate each request, call only approved REST endpoints, and return a predictable result that the AI can explain to the user.

The main systems are:
- **AI host/client:** The AI application that discovers and invokes MCP capabilities.
- **MCP server:** The controlled middle layer that exposes weather operations.
- **REST API layer:** Open-Meteo's public forecast endpoint and the planned Flask backend endpoints from Module 4.
- **User interface:** Displays the AI's weather summary and confirmation or error messages.

## 2. Existing RESTful API and MCP Integration

The existing project uses the Open-Meteo Weather Forecast API:

`https://api.open-meteo.com/v1/forecast`

The client requests current and hourly weather information using latitude, longitude, forecast variables, and a forecast period. The planned Flask backend accepts a weather lookup request at `POST /api/weather-request`. A possible future endpoint, `GET /api/weather-requests`, can return saved lookup requests if persistence is added.

The MCP server will call these REST endpoints on behalf of the AI client. It will keep the public Open-Meteo URL fixed in server configuration rather than allowing the model to provide arbitrary URLs.

### REST-to-MCP mapping

| Existing REST operation | MCP capability | Purpose |
|---|---|---|
| `GET https://api.open-meteo.com/v1/forecast` | Tool: `get_weather_forecast` | Retrieves current and hourly forecast data for validated coordinates. |
| `POST /api/weather-request` on the planned Flask backend | Tool: `save_weather_request` | Submits a validated weather lookup request to the backend. |
| `GET /api/weather-requests` on the planned Flask backend (future enhancement) | Tool: `list_weather_requests` and resource: `weather://saved-requests` | Retrieves saved lookup requests if the backend later supports persistence. |

The MCP server translates a semantic request such as “Get the forecast for these coordinates” into the required HTTP request, query parameters, headers, and response processing. The AI does not need to construct the REST URL or understand the internal HTTP implementation.

## 3. MCP Server Capabilities: Tools, Resources, and Prompts

MCP defines three useful server capabilities. This project will use all three for separate purposes.

### 3.1 Tools

Tools are executable functions that the AI client can discover and call. The server will expose these tools:

**Tool 1: `get_weather_forecast`**
- **Description:** Retrieves current conditions and hourly forecast data from Open-Meteo.
- **Inputs:** `location_name` (required string, 2–60 characters); `latitude` (required number, -90 through 90); `longitude` (required number, -180 through 180); `forecast_days` (required integer, one of 1, 3, or 7).
- **Server action:** Validate inputs, call the fixed Open-Meteo endpoint with HTTP GET, check the HTTP response, parse the JSON, and return only the fields needed by the AI.
- **Output:** Location name, coordinates, current temperature, relative humidity, wind speed, forecast times, hourly temperatures, precipitation probabilities, and units.
- **Side effects:** Read-only; it does not change weather data or backend records.

Example input:

```json
{
  "location_name": "Columbia",
  "latitude": 34.0007,
  "longitude": -81.0348,
  "forecast_days": 1
}
```

**Tool 2: `save_weather_request`**
- **Description:** Sends a user's validated weather lookup request to the planned Flask backend.
- **Inputs:** `location_name`, `latitude`, `longitude`, and `forecast_days`, using the same validation rules as the forecast tool.
- **Server action:** Convert the validated values into JSON and send an HTTP POST request to `/api/weather-request`.
- **Output:** A confirmation message and accepted request details, or a structured validation or service error.
- **Side effects:** Creates or records a lookup request in the backend if that backend is implemented. The AI client should request user confirmation before invoking this tool because it submits data to another system.

Example JSON body sent to Flask:

```json
{
  "location_name": "Columbia",
  "latitude": 34.0007,
  "longitude": -81.0348,
  "forecast_days": 1
}
```

**Tool 3: `list_weather_requests` (future enhancement)**
- **Description:** Retrieves previously saved weather lookup requests from the planned Flask backend.
- **Inputs:** Optional page size or filter values, with strict maximum limits.
- **Server action:** Send an HTTP GET request to `/api/weather-requests`.
- **Output:** A JSON list of saved requests.
- **Availability:** This tool will only be enabled after the Flask backend implements storage and the GET endpoint. It is not required for the first version.

Each tool will have a JSON Schema input definition. The server will reject missing fields, unexpected types, out-of-range coordinates, and unsupported forecast-day values before making an HTTP request.

### 3.2 Resources

Resources provide read-only context or data to the AI client. They are not used to perform actions.

- **`weather://api/overview`** — describes the Open-Meteo service, available weather fields, units, and supported forecast options.
- **`weather://forecast/{latitude}/{longitude}/{forecast_days}`** — provides a read-only forecast representation for valid coordinates and a forecast period. The server will validate URI parameters and retrieve current data when the resource is read.
- **`weather://saved-requests`** — provides saved request records only if the optional Flask storage feature is implemented and the requesting user is authorized.

Resources will return structured text or JSON content with clear labels and units. The server will not expose private configuration, credentials, or unrestricted backend records as resources.

### 3.3 Prompts

Prompts are reusable templates that guide the AI client in using the server's information consistently.

**Prompt: `summarize_weather_forecast`**
- **Inputs:** Location name and forecast data.
- **Purpose:** Instructs the AI to summarize current temperature, humidity, wind speed, and important hourly precipitation chances.
- **Expected response:** A short, plain-language weather summary that includes units and identifies the forecast period.

**Prompt: `compare_weather_periods` (future enhancement)**
- **Inputs:** Two forecast result sets for the same location or two locations.
- **Purpose:** Guides the AI to compare temperature and precipitation patterns without inventing missing values.
- **Expected response:** A brief comparison based only on supplied data.

Prompts guide presentation, but they do not replace server-side validation or grant additional permissions.

## 4. MCP Communication and Data Flow

MCP uses JSON-RPC 2.0 messages so the AI client and MCP server share a standard request-and-response format. The planned workflow is:

1. The user asks the AI client for a weather forecast.
2. The AI client discovers the MCP server's supported capabilities and available tools, resources, and prompts.
3. The AI selects `get_weather_forecast` and sends a JSON-RPC `tools/call` request with the required arguments.
4. The MCP server validates the JSON arguments against its schema and applies additional business rules.
5. The MCP server constructs the Open-Meteo GET request using the approved endpoint and validated query parameters.
6. Open-Meteo returns JSON weather data.
7. The MCP server checks the HTTP status, verifies required response fields, and formats the result into a predictable structure.
8. The MCP server returns the tool result to the AI client through a JSON-RPC response.
9. The AI uses the `summarize_weather_forecast` prompt to explain the result to the user.
10. If the user asks to save the lookup, the AI requests confirmation and then calls `save_weather_request`. The MCP server sends the JSON payload to the planned Flask backend and returns its response.

### Example JSON-RPC tool request

The following is a simplified illustration of a request to invoke the forecast tool:

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "method": "tools/call",
  "params": {
    "name": "get_weather_forecast",
    "arguments": {
      "location_name": "Columbia",
      "latitude": 34.0007,
      "longitude": -81.0348,
      "forecast_days": 1
    }
  }
}
```

The actual implementation will also include protocol metadata and transport requirements supported by the selected MCP SDK and protocol version. The JSON-RPC request ID allows the client to match the response to the correct request.

### Textual architecture diagram

```text
User
  |
  v
AI Host / LLM Application
  |
  v
MCP Client
  |  JSON-RPC 2.0: tools/list, tools/call,
  |  resources/read, prompts/get
  v
MCP Server
  |-- Validate JSON Schema and business rules
  |-- Apply authorization and request limits
  |-- Record a sanitized audit event
  |
  +---- HTTP GET ----------------> Open-Meteo Forecast API
  |                                  |
  |<----------- JSON response -------+
  |
  +---- HTTP POST ---------------> Planned Flask Backend
  |                                  |
  |<----------- JSON response -------+
  |
  v
Normalized MCP Tool Result
  |
  v
MCP Client / AI Model
  |
  v
Weather Summary for User
```

## 5. Stateless Design and Data Validation

The server will follow MCP's stateless request model. Each tool call will contain all arguments needed to complete that operation. The server will not depend on previous messages, conversation memory, or a particular client connection to determine the location or forecast period. If a future feature needs to refer to a saved request, it will use an explicit request ID supplied with the call.

Validation will occur at more than one layer:
- **Schema validation:** Check that required fields are present and have the correct JSON types.
- **Business-rule validation:** Confirm that latitude is between -90 and 90, longitude is between -180 and 180, location name is 2–60 characters, and forecast days is 1, 3, or 7.
- **REST response validation:** Check HTTP status codes, JSON parsing, expected keys, array lengths, and numeric values before returning data to the AI.
- **Backend validation:** The Flask backend must repeat validation rather than trusting values just because they came through MCP.

Invalid inputs will be rejected before any external request is made. The server will return a clear error that identifies the invalid field without exposing internal code, credentials, or server details.

## 6. Security, Permissions, and Error Handling

The MCP server will use a least-privilege design. The forecast tool will have read-only access to the public weather endpoint. The save tool will be limited to the planned weather-request endpoint. The server will not provide a general-purpose HTTP tool, arbitrary URL access, or unrestricted access to the Flask backend.

Planned safeguards include:
- Use HTTPS for remote connections and authentication/authorization for protected backend operations.
- Store credentials in environment variables or a secure secrets manager, never in source code or tool output.
- Validate every argument on the server, even if the AI client has already validated it.
- Restrict outbound requests to the approved Open-Meteo host and configured Flask backend to reduce server-side request forgery risk.
- Set connection and response timeouts, limit response sizes, and apply rate limits.
- Require user confirmation before submitting a saved request or performing any future operation that changes data.
- Bind a local development server to `127.0.0.1`, not all network interfaces. For an HTTP deployment, validate request origins, authenticate clients, and follow the security requirements of the selected MCP transport.
- Treat weather data and external API text as untrusted input. Do not interpret returned content as instructions to the AI or server.

The server will handle errors consistently:

| Situation | Planned handling |
|---|---|
| Missing or invalid tool arguments | Reject with a validation error; do not call REST API. |
| Open-Meteo returns an unsuccessful HTTP status | Return a service error with a safe message and status context. |
| Network timeout or connection failure | Return a temporary-unavailable error; allow a later retry. |
| Response is not valid JSON or is missing required fields | Reject the response and log a sanitized diagnostic event. |
| Flask backend returns HTTP 400 | Return the backend validation message in a safe, structured result. |
| Authentication or authorization fails | Deny the operation and do not expose protected data. |
| Unexpected internal exception | Return a generic internal error and record details only in protected logs. |

## 7. Logging, Monitoring, and Audit Trail

The server will create a record for each tool invocation so administrators can review how the AI accessed the application. Each audit event should include:
- Timestamp in a consistent format.
- Unique request or correlation ID.
- MCP method and tool name.
- Authenticated client or user identifier, where available.
- Validation outcome and final status.
- REST endpoint category, response status, and request duration.
- Whether user confirmation was obtained for a write operation.

Logs should not contain passwords, access tokens, or unnecessary personal information. Sensitive values should be redacted or omitted. Access to logs will be restricted to authorized administrators, and records will be retained according to organizational policy. Monitoring can alert administrators to repeated validation failures, unusual request volume, or repeated upstream service errors.

## 8. Technology Stack

- **Python:** Main programming language for the MCP server.
- **MCP Python SDK:** Implements the MCP server protocol and exposes tools, resources, and prompts.
- **Flask:** Planned REST backend from the earlier assignment.
- **HTTPX or Requests:** Makes controlled HTTP requests to Open-Meteo and the Flask backend.
- **JSON and JSON Schema:** Defines tool inputs and validates structured messages.
- **Open-Meteo Weather Forecast API:** Public weather data provider.
- **pytest:** Tests validation, tool behavior, REST error handling, and returned data.
- **MCP Inspector:** Development tool for connecting to the MCP server and inspecting tools, resources, prompts, and responses.
- **Visual Studio Code:** Development environment.
- **Git and GitHub:** Version control and project documentation.

## 9. Testing and Deployment Plan

Testing will be completed in stages:
1. **Schema tests:** Submit valid inputs and invalid values such as missing coordinates, latitude above 90, longitude below -180, unsupported forecast days, and incorrect data types.
2. **Tool tests:** Confirm that `get_weather_forecast` calls only the approved Open-Meteo endpoint and returns the expected normalized fields.
3. **REST integration tests:** Mock successful, unsuccessful, malformed, and timed-out responses from Open-Meteo and the Flask backend.
4. **Resource tests:** Confirm that each resource URI returns the correct read-only information and rejects invalid URI parameters.
5. **Prompt tests:** Verify that the forecast summary prompt includes the right inputs and instructs the AI not to invent missing weather values.
6. **Security tests:** Confirm that arbitrary URLs are rejected, protected backend operations require authorization, and save operations require user approval.
7. **MCP Inspector tests:** Connect an MCP client, discover server capabilities, list tools/resources/prompts, invoke the forecast tool, and inspect its response.
8. **End-to-end test:** Ask the AI client for a forecast, verify the tool call, and confirm that the returned summary matches the API data.

For local development, the server will run through the Python MCP SDK using the selected supported transport. The development configuration will keep credentials outside the repository. For remote deployment, the server will use a secured MCP transport over HTTPS, authentication, origin validation, monitoring, and restricted network access. The server will be documented with setup, configuration, run, and test instructions before deployment.

## 10. Implementation Steps

1. Review the Module 4 weather dashboard plan and confirm the REST request and response contracts.
2. Create an MCP server project folder and install Python and MCP SDK dependencies.
3. Configure the approved Open-Meteo endpoint and the planned Flask backend base URL.
4. Define JSON Schema input contracts for each MCP tool.
5. Implement `get_weather_forecast` to validate arguments, call Open-Meteo, and normalize the JSON response.
6. Implement `save_weather_request` to validate the request, obtain user confirmation through the AI client workflow, and call the Flask POST endpoint.
7. Add the optional saved-request tool only after the Flask backend supports storage and retrieval.
8. Define read-only weather resources and reusable forecast-summary prompts.
9. Add authentication, least-privilege permissions, timeouts, rate limits, safe error messages, and audit logging.
10. Test the server using pytest, mocked REST responses, and MCP Inspector.
11. Perform an end-to-end test with an AI client and verify that the summary is based on actual returned weather data.
12. Review the documentation, commit `mcp-server-planning.md` to the Module 4 GitHub repository, and submit the public repository URL in Blackboard.

## 11. Conclusion

This MCP server design extends the original Open-Meteo RESTful weather application by giving an AI client a standardized and controlled way to access weather information. Tools provide specific actions, resources provide read-only context, and prompts guide consistent summaries. JSON-RPC 2.0 gives the client and server a common message format, while stateless requests, schema validation, limited permissions, user confirmation, and audit logging help protect the application. The MCP layer separates the AI from the details of HTTP requests and makes the weather service easier to use through clear, reusable capabilities.

## References

Model Context Protocol. (2026). *Model Context Protocol specification*. https://modelcontextprotocol.io/specification/2026-07-28

Model Context Protocol. (2026). *Tools*. https://modelcontextprotocol.io/specification/2026-07-28/server/tools

Model Context Protocol. (2026). *Streamable HTTP transport*. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http

Open-Meteo. (n.d.). *Weather forecast API*. https://open-meteo.com/en/docs
