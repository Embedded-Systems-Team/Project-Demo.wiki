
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
2. Clone the repository
   ```
   git clone https://github.com/Embedded-Systems-Team/position-data-visualizer.git
   ```
3. Install the required python libraries using the requirements file:
   ```bash
   pip install -r requirements.txt
   ```
4. Install the required node js libraries using npm:
   ```bash
   npm i
   ```
5. To run the Flask app, plug in your MBED, open the terminal and type:
   ```bash
   flask run
   ```


### Here is the app.py file for the Flask app:
   ```python
   from flask import Flask, jsonify, render_template
import serial
from flask_cors import CORS
import threading
import time

app = Flask(__name__)
CORS(app)

# In-memory storage for roll and pitch data
orientation_data = {"roll": 0, "pitch": 0}

# Serial port configuration
ser = serial.Serial("COM7", 9600)  # Modify the port and baud rate as per your setup

@app.route("/")
def home():
    return render_template("index.html")

def read_serial_data():
    global orientation_data
    while True:
        try:
            # Assuming data is sent as comma-separated values: roll,pitch
            data = ser.readline().decode().strip().split(',')
            roll = float(data[0])
            pitch = float(data[1])
            orientation_data["roll"] = roll
            orientation_data["pitch"] = pitch
            print(f"Received: ({roll}, {pitch})")
        except Exception as e:
            print("Error reading serial data:", e)
        time.sleep(0.005)

# Starting a background thread to read serial data continuously
def start_background_thread():
    thread = threading.Thread(target=read_serial_data)
    thread.daemon = True  # Daemonize thread
    thread.start()

start_background_thread()

@app.route("/api/get-orientation-data/")
def get_orientation_data():
    return jsonify(orientation_data)

if __name__ == "__main__":
    # start_background_thread()
    app.run(debug=True, port=5000)
   ```

### App Description

This Flask app opens a serial port to read data which is then visualized. Ensure your system has the necessary permissions and drivers to access serial ports.