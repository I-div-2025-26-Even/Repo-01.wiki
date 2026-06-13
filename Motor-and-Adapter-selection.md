# Adapter and Motor Selection for Poojari Robot

## Adapter Selection

### Total Power Requirement

The following components are used in the Poojari Robot:

* 30 RPM DC Motor
* 100 RPM DC Motor
* 12V Water Pump
* Servo Motor
* ESP32
* 2-Channel Relay Module

---

## 1. 12V Power Calculation

### Current Requirement

* 30 RPM Motor = **0.5 A**
* 100 RPM Motor = **0.8 A**
* Water Pump = **0.7 A**
* 2-Channel Relay = **0.1 A**

### Total Current

```
I = 0.5 + 0.8 + 0.7 + 0.1
I = 2.1 A
```

### Power Calculation

```
P = V × I
P = 12 × 2.1
P = 25.2 W
```

### With 30% Safety Margin

```
Pdesign = 25.2 × 1.3
Pdesign = 32.76 W
```

### Adapter Current Requirement

```
I = P / V
I = 32.76 / 12
I = 2.73 A
```

Considering starting current and load fluctuations:

```
Iadapter ≈ 3 A
```

---

## 2. 5V Power Calculation

### Current Requirement

* ESP32 = **0.25 A**
* Servo Motor = **0.5 A**

### Total Current

```
I = 0.25 + 0.5
I = 0.75 A
```

### Power Calculation

```
P = V × I
P = 5 × 0.75
P = 3.75 W
```

### With 30% Safety Margin

```
Pdesign = 3.75 × 1.3
Pdesign = 4.88 W
```

### Adapter Current Requirement

```
I = P / V
I = 4.88 / 5
I = 0.98 A
```

Considering load fluctuations:

```
Iadapter ≈ 2 A
```

---

## Selected Adapters

### Adapter 1: 12V, 3A Adapter

**Used for:**

* 30 RPM Motor
* 100 RPM Motor
* Water Pump
* 2-Channel Relay Module

### Adapter 2: 5V, 2A Adapter

**Used for:**

* ESP32
* Servo Motor

---

# Motor Selection

Motor selection was carried out based on the functional requirements of the **Poojari Robot**.

---

## 1. 30 RPM Motor (Aarati Rotation)

### Required Speed

```
N = 30 RPM
```

### Assumed Torque Requirement

```
T = 2 N·m
```

### Power Calculation

```
P = (2 × π × N × T) / 60

P = (2 × π × 30 × 2) / 60

P = 6.28 W
```

### With 30% Safety Margin

```
Pdesign = 6.28 × 1.3

Pdesign = 8.16 W
```

### Recommended Motor

* **Type:** 12V DC Geared Motor
* **Torque Rating:** ≥ 2 N·m
* **Speed Rating:** 30 RPM
* **Power Rating:** ≈ 10 W
* **Application:** Aarati Rotation Mechanism

---

## 2. 100 RPM Motor (Mechanism Movement)

### Required Speed

```
N = 100 RPM
```

### Assumed Torque Requirement

```
T = 1.5 N·m
```

### Power Calculation

```
P = (2 × π × N × T) / 60

P = (2 × π × 100 × 1.5) / 60

P = 15.7 W
```

### With 30% Safety Margin

```
Pdesign = 15.7 × 1.3

Pdesign = 20.4 W
```

### Recommended Motor

* **Type:** 12V DC Geared Motor
* **Torque Rating:** ≥ 1.5 N·m
* **Speed Rating:** 100 RPM
* **Power Rating:** ≈ 20 W
* **Application:** Ritual Mechanism Movement

---

# Selected Motors

### Motor 1

* **Specification:** 12V, 30 RPM DC Geared Motor
* **Application:** Aarati Rotation Mechanism

### Motor 2

* **Specification:** 12V, 100 RPM DC Geared Motor
* **Application:** Ritual Mechanism Movement

---

# Conclusion

Both motors operate reliably with the selected **12V, 3A power adapter** and provide sufficient torque and speed for the smooth operation of the **Poojari Robot**.

### Final Selections

* ->**12V, 3A Adapter** → 30 RPM Motor, 100 RPM Motor, Water Pump, Relay Module
* -> **5V, 2A Adapter** → ESP32, Servo Motor
* -> **12V, 30 RPM DC Geared Motor** → Aarati Rotation
* -> **12V, 100 RPM DC Geared Motor** → Ritual Mechanism Movement
