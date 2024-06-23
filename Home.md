## gEMA Wiki Page

### Overview

gEMA (gem5 External Modules API) is a flexible and powerful API designed to manage gem5 simulations. It simplifies the configuration, execution, and management of gem5 simulations by providing an easy-to-use HTTP interface. gEMA allows users to interact with gem5 through various endpoints to configure simulation parameters, start simulations, retrieve configurations, and more.

### Features

- **Configuration Management**: Retrieve available configuration options and save user-defined configurations.
- **Simulation Management**: Run simulations based on predefined configurations and manage simulation processes.
- **HTTP Interface**: Interact with gEMA using standard HTTP methods, making it easy to integrate with other tools and systems.
- **Server Control**: Start and stop the gEMA server programmatically.

### Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/{yourusername}/gEMA.git
   cd gEMA
   ```
- gEMA should be located in the gem5 standard library source [here](https://github.com/gem5/gem5/tree/stable/src/python/gem5).

2. **Rebuild gem5 source**
   ```bash
   cd {gem5_home}
   scons build/ALL/gem5.opt -j$(nproc)
   ```

3. **Run gEMA Backend**
   ```bash
   build/ALL/gem5.opt src/python/gem5/gEMA/client.py {port}
   ```
- This will open the gEMA instance on http://localhost:{port}

