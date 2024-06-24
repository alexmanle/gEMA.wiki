### GET /help
Returns a list of available endpoints and their descriptions.

**Response**:
```json
{
  "GET /help": "Displays available endpoints",
  "GET /config/options": "Get configuration options",
  "GET /simulation/saved": "Get saved simulations",
  "PUT /simulation/{config_id}/configure": "Submit user data for simulation configuration",
  "PUT /simulation/{config_id}/run": "Run the simulation",
  "PUT /shutdown": "Shutdown the server"
}
```