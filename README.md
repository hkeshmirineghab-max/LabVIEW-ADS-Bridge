# LabVIEW-ADS-Bridge
A lightweight DLL that connects LabVIEW with Beckhoff TwinCAT using ADS.


A simple, lightweight DLL that enables direct communication between **LabVIEW** and **Beckhoff TwinCAT (ADS)** systems.

This project provides a clean and fast interface to connect, read, and write TwinCAT PLC variables from LabVIEW without the need for .NET wrappers or OPC servers.

---

## 🚀 Features

- Connect to TwinCAT PLCs via IP and AMS Net ID  
- Read and write PLC variables directly from LabVIEW  
- Works with both **32-bit** and **64-bit** LabVIEW  
- Includes **ready-to-run example VIs**  
- Based on the official Beckhoff ADS API (`TcAdsDll`)

---

## 🧩 Installation

1. Copy the appropriate DLL from `/bin` to your LabVIEW project folder.  
2. Open the example VIs in `/LabVIEW_Examples`.  
3. In each VI, set your **PLC IP** and **AMS Net ID**.  
4. Run the VI to connect, read, and write variables.  

---

## 🧠 Example Usage

```text
Connect("192.168.0.100", "5.43.71.198.1.1");
ReadVariable("MAIN.mySpeed", &value);
WriteVariable("MAIN.mySetpoint", 1500.0f);

