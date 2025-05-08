
***

This page provides instructions for setting up the Virtual FTMW Spectrometer (FTMW-SIS) locally on your machine. You will need to install Node.js, Python, and Git to proceed. Note that access to both the frontend and backend repositories is restricted to authorized users.

## Prerequisites

***

- **Node.js** (v14 or higher): Download and install from [nodejs.org](https://nodejs.org/).
- **Python** (v3.8 or higher): Download and install from [python.org](https://www.python.org/downloads/).
- **Git**: Download and install from [git-scm.com](https://git-scm.com/downloads).

The following should happen before attempting to run the FTMW-SIS. Depending on the approach selected, you may not need to perform all the prerequisite steps.

## Frontend Installation

1. Clone the repository:git clone https://github.com/FTMW-Scientific-Simulator/Virtual-FTMW-Spectrometer.git

2. Navigate to the frontend directory:cd Virtual-FTMW-Spectrometer

3. Install the dependencies:npm install

4. Run the frontend:npm start

5.Once running, visit localhost (user interface should be present)
http://localhost:3000/

## Backend Installation

1. Clone the backend repository:git clone https://github.com/FTMW-Scientific-Simulator/Virtual-FTMW-Functions.git cd Virtual-FTMW-Functions

2.Install the dependencies:pip install -r requirements.txt

3.Run the backend:python main.py

## Access the Application
Once both the frontend and backend are running, open your web browser and navigate to http://localhost:3000 to access the Virtual FTMW Spectrometer.


