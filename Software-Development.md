To get started with the touchscreen software, I did some research and found a video that uses my screen model and tests basic code to get started.

ESPHome is used to use graphics and connect the device to Home Assistance if necessary. I found this interesting, and I decided to do it the same way. In short, ESPHome is a tool that reads a configuration file and creates custom firmware that you can then upload to your ESP32 or ESP8266 with their connected sensors.

To install this tool I used the following method through a virtual environment:

1️⃣ Create a virtual environment in a folder called esphome_env:

`python3 -m venv esphome_env`

2️⃣ Activate the virtual environment:

On Linux/macOS:

`source esphome_env/bin/activate`

On Windows (PowerShell):

`esphome_env\Scripts\Activate`

3️⃣ Install ESPHome within the virtual environment:

`pip install esphome`

All ESPHome documentation can be found at the following link: [ESPHome](https://esphome.io/)