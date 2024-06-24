## gEMA Wiki Page

### Overview

gEMA (**g**em5 **E**xternal **M**odules **A**PI) is a flexible and powerful API designed to allow external programs to integrate and manage gem5 simulations. Building upon the gem5 standard library, it simplifies the configuration, execution, and management of simulations by providing an easy-to-use standard HTTP interface. Through various endpoints, gEMA allows external programs to interact with gem5 to  retrieve configuration options, configure simulation parameters, start simulations, and more.

### Features

- **Configuration Management**: Retrieve available configuration options and save user-defined configurations.
- **Simulation Management**: Run simulations based on predefined configurations and manage simulation processes.
- **HTTP Interface**: Interact with gEMA using standard HTTP methods, making it easy to integrate with other tools and systems.
- **Backend Management**: Stop the gEMA server remotely.

### Installation

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/{yourusername}/gem5.git
   cd gem5/src/python/gem5
   git clone https://github.com/{yourusername}/gEMA.git
   cd gEMA
   ```
- gEMA should be located in the gem5 standard library source [here](https://github.com/gem5/gem5/tree/stable/src/python/gem5).

2. **Rebuild gem5 source**
   ```bash
   cd {gem5_home}
   scons build/ALL/gem5.opt -j$(nproc)
   ```
- Using the `ALL` flag when building gem5 will allow access to the most config options.

3. **Run gEMA Backend**
   ```bash
   build/ALL/gem5.opt gEMA/example/client.py {port}
   ```
- This will open the gEMA instance on http://localhost:{port}.

