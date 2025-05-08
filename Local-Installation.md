# Local Installation

This page provides instructions for setting up the Virtual FTMW Spectrometer (FTMW-SIS) locally on your machine. You will need to install Node.js, Python, and Git to proceed. Note that access to both the frontend and backend repositories is restricted to authorized users.

## Prerequisites

Ensure the following tools are installed before proceeding. Depending on your setup, you may not need to perform all steps.

### **Node.js**

- Version 14 or higher. Download and install from [nodejs.org](https://nodejs.org/).
- Verify the version with `node --version` to ensure compatibility.

### **Python**

- Version 3.8 or higher. Download and install from [python.org](https://www.python.org/downloads/).
- Verify the version with `python --version` to ensure compatibility.

### **Git**

- Download and install from [git-scm.com](https://git-scm.com/downloads).
- Verify the installation with `git --version`.

## Frontend Installation

1. Clone the frontend repository (requires authorized access):  
   `git clone https://github.com/FTMW-Scientific-Simulator/FTMW-SIS.git`

2. Navigate to the frontend directory:  
   `cd FTMW-SIS`

3. Install the dependencies:  
   `npm install`

4. Run the frontend:  
   `npm start`

5. Once running, visit `http://localhost:3000` in your browser to see the user interface.

## Backend Installation

1. Clone the backend repository (requires authorized access):  
   `git clone https://github.com/FTMW-Scientific-Simulator/Virtual-FTMW-Functions.git`  
   `cd Virtual-FTMW-Functions`

2. Install the dependencies:  
   `pip install -r requirements.txt`

3. Run the backend:  
   `python main.py`

## Access the Application

Once both the frontend and backend are running, open your web browser and navigate to `http://localhost:3000` to access the Virtual FTMW Spectrometer.

### Troubleshooting Tips

- Ensure both the frontend (`npm start`) and backend (`python main.py`) are running in separate terminal windows.
- If `http://localhost:3000` doesn’t load, check for port conflicts. The backend may use a port like 5000 by default; ensure it doesn’t conflict with other applications.
- If you encounter dependency errors, verify that Node.js (v14+) and Python (v3.8+) are correctly installed and accessible in your terminal.