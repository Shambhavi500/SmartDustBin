# 🗑️ Smart Dustbin – Wet and Dry Waste Separator using Arduino

A smart garbage bin that detects waste, classifies it as **wet** or **dry** with a soil moisture sensor, and uses servo motors to drop it into the right compartment. It promotes automatic waste segregation with simple Arduino-based hardware.

![dustbin image](https://github.com/user-attachments/assets/6f0ff1cf-38b4-43f3-b48d-8c711e768b04)

## 🔧 Components Used

- Arduino Uno
- Soil Moisture Sensor
- Ultrasonic Sensor (HC-SR04)
- 2 × Servo Motors
- Breadboard
- Jumper Wires
- USB Cable / 9V Battery (power supply)

![Components](https://github.com/user-attachments/assets/85af20b2-de4a-49c6-891b-5c514a14baf7)

## 🔌 Pin Connections

| Component | Arduino Pin |
|-----------|-------------|
| Ultrasonic TRIG | D12 |
| Ultrasonic ECHO | D11 |
| Soil moisture sensor (analog out) | A0 |
| Servo 1 – lid | D10 |
| Servo 2 – wet/dry sorter | D9 |

## ⚙️ Working Principle

1. **Waste detection** – The ultrasonic sensor measures distance continuously. When an object comes closer than **15 cm**, Servo 1 opens the lid.
2. **Waste classification** – The soil moisture sensor reading on A0 is checked:
   - Reading **below 530** → classified as **wet** waste (more moisture lowers the reading)
   - Reading **530 or above** → classified as **dry** waste
3. **Sorting** – Servo 2 tilts to 180° for wet waste or 0° for dry waste, holds for 0.5 s, then returns to the centre (90°).
4. **Serial monitor** – Distance, raw moisture and mapped moisture values are printed at 9600 baud for calibration and debugging.

Adjust the `15` cm distance and `530` moisture threshold in [`Smart_Dust_Bin.ino`](Smart_Dust_Bin.ino) to suit your sensor.

## ▶️ Upload the Code

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Open `Smart_Dust_Bin.ino` (the built-in `Servo` library is used).
3. Select **Board → Arduino Uno** and the correct **Port**.
4. Click **Upload**, then open the **Serial Monitor** at 9600 baud.

## 🧪 TinkerCAD Simulation

The circuit was designed and tested in TinkerCAD before building the hardware.

![TinkerCAD Diagram](https://github.com/user-attachments/assets/9f30b6f8-8b0f-4c95-a44c-72281516e212)

**Schematic diagram**

![Smart Dustbin Schematic](https://github.com/user-attachments/assets/2290d4e8-2b52-4cb5-8fed-2750813a8fc6)

## 🎥 Project Video

https://github.com/user-attachments/assets/e85ea1b2-4640-4a18-bb08-575f5641a6eb

## 📁 Files

| File | Description |
|------|-------------|
| `Smart_Dust_Bin.ino` | Arduino sketch |
| `TinkerCAD Diagram.png` | TinkerCAD circuit |
| `Smart Dustbin Schematic Diagram.png` | Schematic diagram |

## 📈 Future Improvements

- Add an LCD or OLED display to show real-time data
- Add IoT monitoring of bin fill level (e.g. Blynk / ThingSpeak)
- Add a garbage compactor or an IR sensor for hand detection

## 🧑‍💻 Developed by

Sanskar Tiwari · Rohan Tatar · Kanishka Salgude · Vrushali Patil · Saamiya Patel · Shambhavi Patil · Aarshia Wani · Vedika Thorat
