# Linux Device Driver (Character Driver)

## 📌 Overview
A simple Linux character device driver written in C. 
Implements basic file operations (`open`, `read`, `write`, `release`) 
to demonstrate kernel module development.

## ⚙️ Tech Stack
- Language: C
- Platform: Linux
- Concepts: Kernel Modules, Device Drivers

## 🚀 How to Run
1. Clone repo
2. Build with `make`
3. Load driver: `sudo insmod driver.ko`
4. Interact via `/dev/simple_driver`

## 📊 Outcome
- Learned Linux kernel module programming
- Hands-on with system-level development
