### /help
```GET http://localhost:{port}/help``` \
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

### /config/options
```GET http://localhost:{port}/config/options``` \
Returns a list of available configuration options.

**Response**:
```json
{
    "SimpleBoard": {
        "board": "clk_freq",
        "memory": [
            "DIMM_DDR5_4400",
            "DIMM_DDR5_6400",
            "DIMM_DDR5_8400",
            "SingleChannelDDR3_1600",
            "SingleChannelDDR3_2133",
            "SingleChannelDDR4_2400",
            "SingleChannelHBM",
            "SingleChannelLPDDR3_1600",
            "DualChannelDDR3_1600",
            "DualChannelDDR3_2133",
            "DualChannelDDR4_2400",
            "DualChannelLPDDR3_1600"
        ],
        "processor": [
            "o3",
            "atomic",
            "minor",
            "timing",
            "kvm"
        ],
        "cache_hierarchy": {
            "NoCache": [
                "membus"
            ],
            "PrivateL1SharedL2CacheHierarchy": [
                "l1d_size",
                "l1i_size",
                "l2_size",
                "l1d_assoc",
                "l1i_assoc",
                "l2_assoc",
                "membus"
            ],
            "PrivateL1PrivateL2CacheHierarchy": [
                "l1d_size",
                "l1i_size",
                "l2_size",
                "membus"
            ],
            "PrivateL1CacheHierarchy": [
                "l1d_size",
                "l1i_size",
                "membus"
            ]
        }
    },
```

### /simulation/saved
```GET http://localhost:{port}/simulation/saved``` \
Return a list of all generated configurations and simulations.

**Response**:
```json
{
    "config_1": {
        "generated_on": "2024-06-23 19:31:15",
        "config": {
            "board": {
                "type": "SimpleBoard",
                "clk": 3.0
            },
            "processor": {
                "isa": "x86",
                "type": "SimpleProcessor",
                "cpu": "timing",
                "ncores": 1
            },
            "memory": {
                "type": "SingleChannelDDR3_1600",
                "size": 2048
            },
            "cache": {
                "type": "PrivateL1CacheHierarchy",
                "l1d_size": 64,
                "l1i_size": 64,
                "l2_size": 0,
                "l1d_assoc": 0,
                "l1i_assoc": 0,
                "l2_assoc": 0
            },
            "resource": [
                "default",
                "x86-hello64-static"
            ]
        },
        "simulations": [
            {
                "sim_id": 1,
                "simulated_on": "2024-06-23 19:31:20",
                "logs": "gem5/m5out/config_1_sim_1"
            }
        ]
    }
}
```

### /simulation/{config_id}/configure
```PUT http://localhost:{port}/simulation/{config_id}/configure``` \
Saves a provided configuration to a corresponding configuration id.
See example configurations [here](https://https://github.com/amanley97/gEMA/https://github.com/amanley97/gEMA/tree/dev/example/configs).

**Response**:
```json
{
  "Configured gem5 object, config_id: 1. Ready to Simulate!"
}
```

### /simulation/{config_id}/run
```PUT http://localhost:{port}/simulation/{config_id}/run``` \
Runs a simulation using the corresponding configuration id.

**Response**:
```json
{
  "Starting simulation id: 1 using configuration id: 1"
}
```

### /shutdown
```PUT http://localhost:{port}/shutdown``` \
Remotely terminates the gEMA backend process.

**Response**:
```json
{
  "message": "Terminating gEMA server process, pid: {pid}"
}
```