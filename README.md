# Distributed Load Tester (JMeter Plugin)

A custom Apache JMeter GUI plugin designed to orchestrate and manage distributed load tests directly from a user-friendly control panel. This plugin ensures that no load is generated on the master machine, delegating all workloads to configured JMeter-server slave instances.

## ⚡ Features

- **Intuitive GUI Controller**: Manage your distributed load tests from a single, easy-to-use Swing-based dialog.
- **Health Checks & Slave Discovery**: Automatically pings slave nodes from a `slaves.properties` file to verify their `UP` / `DOWN` status before starting the test.
- **Execution Modes**:
  - **Parallel Mode**: Fires all slave nodes at the exact same instant for immediate concurrent load.
  - **Sequential Mode (Staggered)**: Delays slave startups incrementally based on the ramp-up time to stagger the traffic smoothly across multiple machines.
- **Workload Distribution**:
  - **Equal Distribution**: Auto-splits total users evenly across all active Thread Groups.
  - **Custom Ratio**: Distribute traffic according to custom defined weights (e.g., `Login:30, Browse:50, Checkout:20`).
- **Auto-Stop Logic**: Evaluates Total Execution Time (`Ramp-up + Duration`) and gracefully halts remote test engines automatically.
- **Live Metrics & Summaries**: Streams execution logs and collects live metrics (Error Rate, Avg/Min/Max Response, P80/P90, Throughput), presenting them in a clean summary popup upon completion.

## 📦 Installation

1. Compile the plugin JAR file by running Maven in the project directory:
   ```bash
   mvn clean package -DskipTests
   ```
2. Copy the resulting `distributed-load-tester-1.0.0.jar` from the `target/` directory.
3. Paste the `.jar` into your JMeter installation's `lib/ext` folder.
4. Restart Apache JMeter.

## 🚀 Usage Guide

1. **Open the Controller**: Launch JMeter and open the "Distributed Load Tester" from your custom plugins menu.
2. **Configure Paths**: 
   - Select your base `.jmx` test plan.
   - Point to a `slaves.properties` file containing your remote hosts (e.g. `remote_hosts=192.168.1.10,192.168.1.11`).
3. **Set Parameters**: Define Total Users, Ramp-up Time (seconds), and Test Duration (seconds).
4. **Check Slaves**: Click `🔍 Check Slave Health` to discover nodes and verify they are listening on the RMI port.
5. **Start Test**: Click `▶ Start Distributed Test`. The plugin will:
   - Calculate thread allocations.
   - Inject the appropriate duration and stagger delays.
   - Start the test remotely and stream progress to the Execution Log.
6. **Review Summary**: Once the test hits the defined Test Duration, it will stop automatically and show a performance metrics summary popup.

## 🛠 Project Structure

- `src/main/java/com/antigravity/jmeter/distributed/ui/` - Contains the Swing GUI components (Controller, Status Panel, Log Panel).
- `src/main/java/com/antigravity/jmeter/distributed/core/` - The core orchestration logic (Execution Modes, Test Executor, Health Checks, Thread Modifier).
- `samples/` - Included sample `.jmx` plans and properties files for quick testing.
