# 🛠️ Ghauri GUI

A simple desktop **GUI** for [Ghauri](https://github.com/r0oth3x49/ghauri),  
built with **Python + PySide6** and packaged as a Windows executable.  

This tool helps penetration testers run SQL Injection scans faster without repeatedly creating request files (`-r`).  
Just copy a raw HTTP request from **Burp Suite** → paste it → click **Run**.  

---

## ✨ Features

- 🚀 **Time-saving**: no need to create `request.txt` manually for every scan.  
- ⚡ **Flexible**: supports both **GET** and **POST** requests.  
- 🖥️ **User-friendly**: one GUI window to manage everything.  
- 🔍 **Powerful**: supports all Ghauri features (boolean-based, time-based, dump DB, etc.).  
- 💻 **Windows-ready**: works on Windows, with support for **Local (Windows PATH)** and **WSL (Windows Subsystem for Linux)** modes.  

---

## 🔧 How to Use Ghauri GUI (.exe)

### 1️⃣ Install Ghauri in WSL
- Make sure **WSL2** is enabled on Windows. If not, run:  
  ```bash
  wsl --install -d kali-linux


(Restart if required) Open Kali Linux in WSL:

 wsl -d kali-linux


Install Python & pip (if not installed):

sudo apt update && sudo apt install -y python3-pip


Install Ghauri:

pip3 install ghauri
ghauri --version


✅ If the version appears, Ghauri is installed correctly.

2️⃣ Run Ghauri GUI (.exe)

Download GhauriGUI.exe from the Releases section.

Save it in a permanent folder, e.g. C:\Tools\GhauriGUI.

Double-click GhauriGUI.exe to launch the application.

On the first run, it will automatically create folders:

requests\ → temporary request files

logs\ → scan logs


3️⃣ Usage

In Burp Suite, copy the raw HTTP request (GET/POST).

Paste the raw request into the top panel of Ghauri GUI.

Enter the parameter you want to test (e.g., id, shift).

Select Run mode → WSL (kali-linux).

Click Run → scan results will appear in the log panel.

Click Stop to cancel the scan if needed.


4️⃣ Notes

⚠️ WSL mode is required: this .exe relies on Ghauri installed inside Kali Linux via WSL.

🕵️ If you want to inspect payloads in Burp Suite, enable the Proxy option:

http://127.0.0.1:8080


📂 Scan logs are automatically saved in the logs\ folder.

✍️ Credits

👨‍💻 Original Author (Core Tool): [Nasir Khan (r0oth3x49)](https://github.com/r0oth3x49/ghauri)

🖼️ GUI Version Maintainer: Raflesiait

This project only provides a desktop GUI wrapper.
All SQL Injection features are powered by the original Ghauri tool.


📜 License

This project is licensed under the MIT License
MIT License  
Copyright (c) 2022–2025 Nasir Khan  
Copyright (c) 2025 Isriade putra  

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
