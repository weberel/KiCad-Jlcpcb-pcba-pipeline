# Guide for Designing Assembled PCBs in KiCad and Ordering Them Through JLCPCB

This guide is an introduction to PCB design in KiCad, but is mainly intended to show how to set up KiCad for easy and straightforward ordering through JLCPCB.

## Pipeline

KiCad will be set up in a way that all selected parts are available on JLC parts. This is achieved with a plugin (https://github.com/CDFER/JLCPCB-Kicad-Library?tab=readme-ov-file) for basic parts and a Python tool (https://github.com/enduity/easyeda2kicad) for extended parts. Then the design is converted to JLCPCB-suitable production files via a KiCad plugin (https://github.com/bouni/kicad-jlcpcb-tools). The files can then be imported into the JLCPCB website (https://jlcpcb.com/), where the design can be ordered.

```
JLCPCB-Kicad-Library
                    ├── KiCad ── KiCAD JLCPCB tools ── JLCPCB website
       easyeda2kicad
```

### JLCPCB Component Library

This setup takes advantage of the fact that JLCPCB mostly uses LCSC parts (https://www.lcsc.com/) and that LCSC has a very extensive library of parts.

JLCPCB uses **basic** and **extended parts**. Basic parts consist of mostly resistors, capacitors, and other commonly used parts and can be included in the design with no additional cost apart from the part cost itself. More specialized parts belong to the extended library. To include these, a worker has to change a parts reel by hand; therefore, each extended part in the design adds an additional $2 service fee per order.

To see if a part is basic or extended, you can search it on the JLCPCB parts website. LCSC has a nicer catalog with better search filtering, so it might be faster to search a part first on LCSC and then search it on JLCPCB via its LCSC number.

### JLCPCB

JLCPCB is one of the largest PCB manufacturing companies in the world, based in China. They can deliver assembled and non-assembled circuit boards extremely fast and at low cost. When uploading files for orders, they are private and not available to the public; however, the service might be unsuitable for sensitive or proprietary data.

### KiCad

KiCad is a free, open-source software suite for electronic design automation.

## Setup

### 1. Download and Install KiCad

Follow the instructions on the official KiCad website: https://www.kicad.org/download/

### 2. Install Both Plugins

For the JLC fabrication tool, simply go to the KiCad plugin manager and search for ```KiCAD JLCPCB tools```. Additional information is available at: https://github.com/bouni/kicad-jlcpcb-tools.

The JLC PCB basic library is not available directly in the plugin manager. Follow the instructions on https://github.com/CDFER/JLCPCB-Kicad-Library?tab=readme-ov-file.

### 3. Install Extended Parts Tool

As the JLCPCB library plugin only covers basic parts, a tool is needed to import extended parts. For this, a Python tool is used to convert EasyEDA parts (JLCPCB's EDA) to KiCad parts. Follow the instructions on: https://github.com/enduity/easyeda2kicad.

## Usage

When placing a symbol in the circuit designer, only use parts from the following libraries:
![JLCPCB parts](img/JLCPCB_Libraries.png)

These are all the basic parts available on JLCPCB. If a part you need is not contained in these libraries, search it on LCSC (https://www.lcsc.com/). If it is available (you can also buy non-available parts through the JLCPCB parts manager), copy the LCSC number and use the following terminal command to import it into KiCad: ```easyeda2kicad --full --lcsc_id=C2040```. If you have added the library correctly, then the parts should show up in the symbol placing tool under:
![easyeda2kicad parts](img/easyEDA_Library.png)

Using these two component sources, you should be able to design almost any circuit. After you finish your PCB design, you convert it using the JLCPCB tools plugin. By clicking the corresponding button in the PCB designer, the following window opens:
![JLCPCB tools](img/JLCPCB_tool.png)

Simply check all the parts you want to have placed, both for BOM and POS, and click "Generate" in the top left corner. For parts you want to have the footprint placed but not the actual component (like through-hole connectors for wires), uncheck both BOM and POS.

Now the PCB can be ordered from JLCPCB. Simply upload the generated Gerber file, configure the number of PCBs you want to order (minimum 5), if you want to, select lead-free solder, and check PCBA. Then click next, upload both your BOM and POS files, and continue to checkout. If any parts are not available, it will show you and you get the chance to replace them.

## KiCad Basics

This section shows the absolute basics of KiCad. A project consists of a circuit and a PCB design. Ideally, they are always connected, meaning a symbol in the circuit corresponds to a footprint on the PCB.

### Circuit Screen

A PCB design starts as a circuit. Here all components are placed and connected. The basic operations are highlighted in the following screenshot:
![Circuit Screen](img/circuit_screen.png)

### PCB Screen

After the circuit is finished, we switch to the PCB design screen. Here we first update the PCB from the circuit view. This places all components on the PCB and highlights the needed connections. When any changes are made in the circuit screen, we need to update the PCB again. After the PCB is done, it can be exported using the JLCPCB tools plugin button. The following screenshot shows the basic functions in the PCB designer:
![PCB Screen](img/PCB_screen.png)

### Tips

Net labels can be used to label and connect pins without having to draw a connection. In general, the standard **two-layer** board is enough for most designs; it is the standard option in KiCad. Most designs benefit from a **ground plane**, meaning the bottom side of the PCB is covered in a copper layer connected to ground. This makes it easy to connect every component to ground by a via and also helps with EMI. You can still make other connections on the ground plane; just make sure that there are no isolated ground plane areas. A via is used to connect two copper layers. For designs that don't exceed 500 mA and don't operate at high frequencies, **track width** is not important. Simply use the track width of the component you are connecting to. For higher currents, check appropriate track sizes.

## Alternatives

An even easier solution for ordering from JLCPCB is to use their own EasyEDA circuit design software. KiCad, however, offers a lot of advantages over EasyEDA and is the commonly used circuit design software.

## Disclaimers

This guide was written in 2025. Due to the nature of GitHub projects and fast-changing software, this guide might become outdated quickly.