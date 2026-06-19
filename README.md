# JMeter BlazeMeter Demo

A Apache JMeter performance and load testing project for the BlazeMeter demo application (blazedemo.com).

## Overview

This project contains a JMeter test plan (`jmeter_blazedemo.jmx`) that simulates HTTP requests to the BlazeMeter demo website. The test plan includes:
- HTTP request defaults and cookie management
- User-defined variables for easy configuration
- Thread group configuration for load testing
- Support for various HTTP methods and request types

## Prerequisites

- **Apache JMeter** (version 5.6 or higher)
  - Download from: https://jmeter.apache.org/download_jmeter.cgi
  - Requires Java Runtime Environment (JRE) 8 or higher

- **Java** (JDK/JRE 8+)
  - Verify installation: `java -version`

## Installation

1. **Install Apache JMeter:**
   - Download the latest version from the official Apache JMeter website
   - Extract the archive to your desired location
   - Add JMeter's `bin` directory to your system PATH (optional but recommended)

2. **Clone or download this repository:**
   ```bash
   git clone <repository-url>
   cd jmeter_blazedemo
   ```

## Project Structure

```
jmeter_blazedemo/
├── jmeter_blazedemo.jmx    # Main JMeter test plan
├── README.md               # This file
└── results/                # Test results directory (created after running tests)
```

## Usage

### Running the Test Plan (GUI Mode)

1. Open JMeter:
   ```bash
   jmeter
   ```
   Or on Linux/Mac:
   ```bash
   ./jmeter.sh
   ```

2. Open the test plan file:
   - Click `File` → `Open` or press `Ctrl+O`
   - Navigate to and select `jmeter_blazedemo.jmx`

3. Configure test parameters as needed in the User Defined Variables section

4. Click the green "Start" button or press `Ctrl+Enter` to run the test

### Running the Test Plan (Command Line Mode - Headless)

```bash
jmeter -n -t jmeter_blazedemo.jmx -l results/test_results.jtl -j jmeter.log
```

**Options explanation:**
- `-n` : Non-GUI mode
- `-t` : Path to the test plan (.jmx file)
- `-l` : Path to output results file (.jtl format)
- `-j` : Path to log file

### Generate HTML Report from Results

```bash
jmeter -g results/test_results.jtl -o results/html_report
```

## Configuration

The test plan includes the following user-defined variables that can be modified:

| Variable | Default Value | Description |
|----------|---------------|-------------|
| `host` | blazedemo.com | Target host domain |
| `scheme` | http | HTTP protocol (http or https) |
| `port` | 443 | Port number |
| `cardNumber` | 111111111 | Test card number for demo purposes |

To modify these values:
1. Open the test plan in JMeter GUI
2. Right-click on "User Defined Variables" element
3. Update the values as needed
4. Save the file

## Test Results

After running tests, results are typically stored in `.jtl` format (JMeter Test Log). Results can be:
- Viewed in JMeter GUI (View Results Tree, Summary Report, etc.)
- Analyzed using command-line tools
- Converted to HTML reports for presentation

## Common JMeter Viewers

In JMeter GUI, you can add the following listeners to view results:
- **View Results Tree** - Detailed view of each HTTP request and response
- **Summary Report** - Aggregate statistics (average, min, max, throughput, etc.)
- **Graph Results** - Visual graphs of response time and throughput
- **Aggregate Graph** - Comparison graphs of multiple requests

## Troubleshooting

- **Connection refused errors:** Check if the target host is reachable and the port is correct
- **Memory issues:** Increase JMeter heap size by modifying `jmeter.bat` or `jmeter.sh`:
  ```bash
  set JVM_ARGS=-Xmx1024m -Xms1024m
  ```
- **SSL/TLS errors:** Ensure HTTPS configuration is correct if testing HTTPS endpoints

## References

- [Apache JMeter Documentation](https://jmeter.apache.org/documentation/index.html)
- [JMeter Best Practices](https://jmeter.apache.org/usermanual/best-practices.html)
- [BlazeMeter Demo Site](https://www.blazedemo.com)

## License

This project is provided as-is for testing and educational purposes.
