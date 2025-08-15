# Villain Framework Reverse Shell Report
1## ⚙️ Setup Info
- Payload: `windows/reverse_tcp/powershell`
- LHOST: 192.168.56.1
- LPORT: mtu 1500

## 🔁 Payload Delivery Method
- Describe how you executed it on the target VM.

## 🖥️ Captured Info
- Hostname: LAPTOP-ETS603NN
- IP Address: 192.168.56.1
- User: hp

## 🔎 Enumeration Performed
```powershell
whoami
ipconfig
systeminfo

## 🖼️ Screenshots
![First evidence](screenshots/vil2.png)
![whoami](screenshots/vil1.png)
![Session evidence](screenshots/vil3.png)