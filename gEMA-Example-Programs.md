## Host
Below is an example program that runs the gEMA backend server.

```python
# Example gEMA host.
from gEMA import *

if __name__ == "__m5_main__":
    app = gEMA(port=8080)
    app.run()
```
See [host.py](https://github.com/amanley97/gEMA/blob/main/example/host.py) for a more comprehensive example.
### Usage
```bash
build/ALL/gem5.opt host.py
```

## Client
Below is an example program that retrieves the gem5 configurations through the gEMA interface.

```python
# Example client to interact with gEMA host.
import requests

def get_config(base_url):
    endpoint = "/config/options"
    response = requests.get(base_url + endpoint)
    return handle_response(response)

def handle_response(response):
    if response.status_code == 404:
        return "Error: Endpoint not found"
    if response.status_code == 400:
        return f"Bad Request: {response.text}"
    if response.status_code == 500:
        return f"Server Error: {response.text}"
    return response.text

def check_port(base_url):
    try:
        response = requests.get(base_url)
        return response.status_code in {200, 404}
    except requests.exceptions.ConnectionError:
        return False

if __name__ == "__main__":
    base_url = "http://localhost:8080"

    if not check_port(base_url):
        print("Error: Cannot connect to port 8080. Please ensure the server is running and the port is correct.")
    else:
        print("Config Endpoint Response:")
        response = get_config(base_url)
        print(response)
```
See [client.py](https://github.com/amanley97/gEMA/blob/main/example/client.py) for a more comprehensive example.
### Usage
```bash
python3 client.py
```