# 🚀 SMS-BOMBER Kurulum ve Çalıştırma Kılavuzu

Bu araç hem **Windows** hem de **Android (Termux)** ortamlarında çalışacak şekilde uyumlu olarak geliştirilmiştir. Bilgisayarınız veya telefonunuz için aşağıdaki kod bloğunu tek seferde kopyalayıp terminalinize yapıştırarak kurulumu tamamlayabilirsiniz.

---

## 🪟 1. Windows Kurulum Kodları

Windows terminalinizi (CMD veya PowerShell) açın, aşağıdaki kod kutusunun tamamını tek seferde kopyalayıp yapıştırın ve Enter tuşuna basın:

```cmd
winget install Python.Python.3.12 --silent && winget install Git.Git --silent && git clone https://github.com && cd SMS-BOMBER && pip install -r requirements.txt && python sms.py
```

---

## 🤖 2. Termux (Android) Kurulum Kodları

Termux uygulamasını açın, aşağıdaki kod kutusunun tamamını tek seferde kopyalayıp yapıştırın ve Enter tuşuna basın:

```text
pkg update && pkg upgrade -y && pkg install python git -y && git clone https://github.com && cd SMS-BOMBER && pip install -r requirements.txt && python sms.py
```

---

## 🔄 Sonraki Çalıştırmalar

İlk kurulum tamamlandıktan sonra, aracı ilerleyen zamanlarda tekrar başlatmak için sadece şu iki komutu sırasıyla yazmanız yeterlidir:

```text
cd SMS-BOMBER
python sms.py
```
