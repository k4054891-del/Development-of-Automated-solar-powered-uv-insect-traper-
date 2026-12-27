#Automated Solar-Powered UV Insect Trapper for Pest Control

An eco-friendly, off-grid smart agricultural pest management system designed to reduce reliance on chemical pesticides and continuous grid electricity [3-5]. The system uses solar photovoltaic energy to power an ultraviolet attraction light and a high-voltage elimination grid during peak nocturnal pest hours, controlled autonomously by an Arduino Nano [1, 3, 6, 7].

### 🌟 Key Features
* **Solar Energy Storage**: Powered by a 37 × 39 cm photovoltaic solar panel and a 7.4V (2S) Li-ion battery pack with BMS protection [1, 8].
* **Autonomous Sensor Control**: Microcontroller logic monitors ambient light via an LDR sensor and restricts trapping to 6:00 PM – 10:00 PM using a DS1307 Real-Time Clock module [1, 6, 9-11].
* **Selective UV & Grid Trapping**: Activates a 24V UV LED (365 nm) and an outer high-voltage grid through staggered dual-relay outputs to neutralize flying pests into a bottom collection tray [1, 12-14].
* **Rain Safety Interlock**: An integrated raindrop sensor immediately cuts power to high-voltage components during rainfall, enforcing a 5-minute (300,000 ms) hysteresis delay before safe re-activation [1, 10, 15-17].
* **Visual Status Indicators**: LED diagnostic indicators display system state (Standby, Active Trapping, Rain Fault) [1, 13, 18].
``` [1-18]

