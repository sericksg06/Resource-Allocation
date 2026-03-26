# Resource-Allocation-Software

🖥️ Smart Resource Allocation System (SRAS)
A professional-grade Java desktop application designed to optimize the distribution of tasks among available resources (employees, machines, or systems). This project uses a Best-Fit Allocation Algorithm to ensure balanced workloads and prevent resource burnout.

![alt text](https://img.shields.io/badge/Java-17%2B-orange.svg)

![alt text](https://img.shields.io/badge/UI-Swing-blue.svg)

![alt text](https://img.shields.io/badge/Algorithm-Best--Fit-green.svg)

🌟 Key Features

1. Smart Allocation Engine
Skill Matching: Tasks are only assigned to resources that possess the required skill or category.

Capacity Management: Prevents allocation if the task workload exceeds the resource's remaining capacity.

Optimization: Automatically selects the "Least Loaded" resource to ensure a balanced distribution across the team.

2. Resource & Task Management
Resource Tracking: Monitor Name, Type, Skill, and real-time Utilization percentage.

Task Control: Manage task priorities (High, Medium, Low) and track life-cycles (Pending → Allocated → Completed).

Visual Warnings: Real-time dashboard highlights "Critical Load" resources (usage > 90%).

3. Data Persistence
Automatic Save/Load: All data is stored in local .csv files.

Reliability: The system automatically recovers the last state upon startup.

🛠️ Architecture & Logic
The project follows a modular Object-Oriented Design:

Resource & Task: Data models with encapsulation.

AllocationEngine: The core logic layer. It performs a three-step check:

Filter: Identifies resources with the matching Skill.

Validate: Ensures remaining capacity 
≥
≥
 task workload.

Optimize: Assigns the task to the resource with the lowest current workload.

FileHandler: Manages I/O operations and CSV parsing.

SmartResourceGUI: A modern, tabbed interface built with GridBagLayout and BorderLayout.

📂 Project Structure
code
Text
SmartResourceApp/
├── Resource.java           # Resource Model (ID, Name, Capacity, etc.)
├── Task.java               # Task Model (Priority, Skill Requirement, Status)
├── AllocationEngine.java   # Smart Logic & Allocation Algorithm
├── FileHandler.java        # CSV Data Persistence
├── SmartResourceGUI.java   # Main UI & Application Entry Point
├── resources.csv           # (Auto-generated) Resource Database
└── tasks.csv               # (Auto-generated) Task Database
🚀 Getting Started

Prerequisites
Java Development Kit (JDK) 11 or higher.

A Terminal or an IDE (VS Code, IntelliJ, Eclipse).

