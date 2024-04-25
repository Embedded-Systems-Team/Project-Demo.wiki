
# Visualization Setup and Code

## Setup to Install Node.js

1. Download the Node.js installer for your platform from the [official Node.js website](https://nodejs.org/).
2. Run the installer and follow the on-screen instructions to complete the installation.
3. Verify the installation by opening a terminal or command prompt and typing:
   ```bash
   node --version
   ```
   This should display the installed version of Node.js.

## Flask App for Visualization

### Installation Instructions

1. Ensure Python is installed on your system. If not, install Python from [python.org](https://www.python.org/).
2. Install the required libraries using the requirements file:
   ```bash
   pip install -r requirements.txt
   ```
3. To run the Flask app, navigate to your project directory in the terminal and type:
   ```bash
   export FLASK_APP=app.py  # Use `set` instead of `export` on Windows
   flask run
   ```

### App Description

This Flask app opens a serial port to read data which is then visualized. Ensure your system has the necessary permissions and drivers to access serial ports.