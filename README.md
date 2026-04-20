# FuzzyCast AI: Cognitive Weather Forecasting
**A Soft Computing Implementation of a Mamdani Fuzzy Inference System (FIS)**

---

## 📋 Project Overview
FuzzyCast AI is an intelligent forecasting system designed to handle the **vague, imprecise, and non-linear nature** of meteorological data. Unlike "crisp" logic (True/False), FuzzyCast uses **Soft Computing** principles to model weather patterns using linguistic variables like *"Slightly Warm"* or *"Moderately Humid"*.

This project was built for the **Soft Computing** viva, demonstrating:
1. **Fuzzy Logic (FL)** for decision-making.
2. **Mamdani Inference Model** for rule processing.
3. **Hybrid Potential**: Designed to work alongside Neural Networks (like the e-CropGuard vision system).

---

## 🧠 Soft Computing Architecture

### 1. Fuzzification (Input Mapping)
We map numerical sensor data (Temperature, Humidity, Wind Speed) onto **Fuzzy Sets** using Membership Functions (MFs).

- **Triangular MFs (TMF)**: Used for intermediate states (e.g., "Medium Temp").
- **Trapezoidal MFs (TrMF)**: Used for extreme edge states (e.g., "Low" or "High").

```mermaid
graph LR
    Input[Crisp Input: 28°C] --> Fuzz[Fuzzification]
    Fuzz --> SetA[Low: 0.0]
    Fuzz --> SetB[Medium: 0.3]
    Fuzz --> SetC[High: 0.7]
```

### 2. Fuzzy Rule Base (Knowledge Representation)
The system uses a set of **9 heuristic rules** represented as linguistic IF-THEN statements.
- **Example Rule**: *IF Temperature is High* **AND** *Humidity is Low* **THEN** *Weather is Sunny*.
- **Operator**: We use the **Min T-Norm** (Intersection) for the AND operator in rule antecedents.

### 3. Inference & Aggregation
Multiple rules can "fire" simultaneously with different strengths. The engine aggregates these firing strengths using the **Max S-Norm** (Union) to determine the output distribution.

### 4. Defuzzification
The resulting fuzzy output is converted back into a crisp classification and confidence score using categorical normalization.

---

## 🛠 Features for Viva
- **Live Membership Visualization**: Real-time SVG rendering of membership curves.
- **Rule Strength Monitoring**: Live view of which linguistic rules are "firing" based on inputs.
- **Dynamic Confidence Engine**: Calculates the reliability of the fuzzy prediction.
- **Hybrid AI Context**: The frontend is built to eventually ingest data from Deep Learning models (like the e-CropGuard vision engine).

---

## 🎓 Viva Q&A (Soft Computing Focus)

### Q1: Why use Fuzzy Logic instead of traditional logic?
**Answer**: Traditional weather models use hard thresholds (e.g., if Temp > 30, it is Hot). However, 29.9°C is also "Hot" to a human. Fuzzy logic allows us to model this "partial truth" (membership between 0 and 1), making the system more robust to sensor noise and human-like in reasoning.

### Q2: What is the benefit of a Mamdani FIS?
**Answer**: Mamdani models are highly intuitive and use linguistic variables that are easy for experts (like agronomists) to define. They provide a clear "white-box" reasoning path compared to "black-box" neural networks.

### Q3: How do you handle the AND in your rules?
**Answer**: We use the **Minimum operator** (T-Norm). If a rule says "Temp is High (0.8) AND Humidity is Low (0.4)", the overall rule strength is limited by the weakest link, which is 0.4.

### Q4: How could this be improved further?
**Answer**: We could implement an **ANFIS (Adaptive Neuro-Fuzzy Inference System)** where a Neural Network learns and tunes the membership function parameters (a, b, c) automatically from historical weather data.

---

## 📂 Project Structure
- `src/lib/fuzzy.ts`: The core mathematical engine (Mamdani FIS).
- `src/store/fuzzy-store.ts`: State management for inputs and history.
- `src/components/screens/FuzzyVizScreen.tsx`: SVG-based membership visualizer.
- `src/components/screens/RulesScreen.tsx`: The rule evaluation interface.

---

## 🚀 Technical Stack
- **Framework**: React + TypeScript + Vite
- **Styling**: Tailwind CSS + Shadcn UI
- **Visualization**: Custom SVG + Framer Motion (for micro-animations)
- **State**: Zustand (with Persistence)

---

**Developed for Academic Viva Presentation - 2026**
*Keywords: Soft Computing, Fuzzy Inference System, Mamdani Model, Agricultural AI.*
