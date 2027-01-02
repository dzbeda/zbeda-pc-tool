# Zbeda PC Tool

A small Windows app that checks a PC and helps you keep it up to date. You choose what to install. In English and Hebrew.

**[Download ZbedaPCScan.exe](https://github.com/dzbeda/zbeda-pc-tool/raw/main/ZbedaPCScan.exe)**

[Download the demo video](https://github.com/dzbeda/zbeda-pc-tool/raw/main/ZbedaPCTool-demo.mp4) (53 seconds, 8 MB, no sound)

Email: [zbedaops@gmail.com](mailto:zbedaops@gmail.com) | [LinkedIn](https://www.linkedin.com/in/davidzbeda) | [Medium](https://medium.com/@david-dudu-zbeda)

## What it does

- Finds missing and outdated **drivers**, and installs the ones you choose
- Finds **app updates**
- **Installs popular apps** from one list: browsers, office, home, gaming, AI, development and DevOps
- Sets up **WSL** (Linux inside Windows), and adds Docker, Kubernetes and cloud tools to it
- Shows the **hardware**, the firmware version, and the health of the disks and battery
- Checks **Windows security**, and shows problems that Windows has found
- Gives the PC a **score** for office work, gaming and both, with what can improve it
- Finds **printers** on the network and adds them
- Works **without internet** too, with drivers from a folder or a USB stick
- Makes a **PDF report** of the PC

## How to use it

1. Download the file and open it. There is nothing to install.
2. Windows may show "Windows protected your PC", because the app is not signed. Press **More info**, then **Run anyway**.
3. The app opens in your browser. Press **Scan computer**.
4. Tick what you want to install.

Needs Windows 10 or 11.

## Good to know

- A scan changes nothing on the PC. Before it changes drivers, the app can make a Windows restore point.
- The app never changes the BIOS.
- To find updates and apps, it asks Windows Update, winget, Microsoft's catalogs and the PC maker's site. Linux tools come from their official sources.
- Save your work before you install, and keep a backup of important files.
