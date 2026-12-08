# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |Tharun R | **Reg. No.:** |26007373 |
|---|---|---|---|
| **Date:** |8/12/2026 | **Batch / Section:** |19EE305-260DJ121 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).



## CIRCUIT DIAGRAMS

Line regulation

<img width="1600" height="786" alt="image" src="https://github.com/user-attachments/assets/e65dd8b5-5256-443a-8575-d63fafc975c7" />


Load  regulation

<img width="1600" height="859" alt="image" src="https://github.com/user-attachments/assets/c6891b1d-2e26-42b5-ba95-e89246895fa9" />



### LINE REGULATION CIRCUIT

<img width="1130" height="720" alt="Line_Reg_Circuit" src="https://github.com/user-attachments/assets/6226cb77-cded-4633-af72-35590e86ec09" />

### LOAD REGULATION CIRCUIT

<img width="1090" height="724" alt="Load_Reg_Circuit" src="https://github.com/user-attachments/assets/a4e451ac-5aef-4282-a17a-471cae04ef68" />


## TABULATION

### 1. LINE REGULATION (RL = 2000 Ω, constant)

| S.No | Input Voltage (V) | Output Voltage (V) |
|---|---:|---:|
| 1 | 30 | 10.10 |
| 2 | 40 | 10.12 |
| 3 | 50 | 10.14 |
| 4 | 60 | 10.16 |
| 5 | 70 | 10.18 |
| 6 | 80 | 10.20 |
| 7 | 90 | 10.22 |
| 8 | 100 | 10.24 |
| 9 | 110 | 10.26 |
| 10 | 120 | 10.28 |

### 2. LOAD REGULATION (Vin = 30 V, constant)

| S.No | Load Resistance (Ω) | Output Voltage (V) |
|---|---:|---:|
| 1 | 100 | 9.80 |
| 2 | 200 | 9.85 |
| 3 | 300 | 9.89 |
| 4 | 400 | 9.92 |
| 5 | 500 | 9.95 |
| 6 | 600 | 9.98 |
| 7 | 700 | 10.00 |
| 8 | 800 | 10.03 |
| 9 | 900 | 10.05 |
| 10 | 1000 | 10.08 |

## FORMULAE

### LINE REGULATION

% Line Regulation = Change in Output Voltage / Change in Input Voltage

% Line regulation = (ΔVo / ΔVin) × 100

### LOAD REGULATION

% Load Regulation = (No-load Voltage - Full-load Voltage) / Full-load Voltage) × 100

% Load regulation = (VNL − VFL) / VFL × 100

## SERIES RESISTANCE

Series resistance, Rs = (Vin − Vz) / (Iz + IL)

## MODEL GRAPHS

### LINE REGULATION GRAPH (Vin vs Vo)

<img width="1600" height="1000" alt="line_regulation_graph" src="https://github.com/user-attachments/assets/17dc8555-b812-4d98-ab91-bcde273c26d6" />

### LOAD REGULATION GRAPH (RL vs Vo)

<img width="1600" height="1000" alt="load_regulation_graph" src="https://github.com/user-attachments/assets/9d741239-4ea9-4bea-8c89-a9884d2f8995" />

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
