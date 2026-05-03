# Operating System Simulator

A comprehensive Java-based Operating System Simulator built with Swing. It provides an interactive GUI to visualize core OS concepts. The application features a database-backed system for managing job and ready queues. It simulates CPU scheduling (FCFS, SJF, RR, Priority), Gantt chart generation, and memory, hardware, and I/O protection.

## Features

- **CPU Scheduling Algorithms**: Supports First Come First Serve (FCFS), Shortest Job First (SJF) Preemptive and Non-Preemptive, Round Robin (RR), and Priority Scheduling.
- **Queue Management**: Database-backed Job Queue and Ready Queue visualization.
- **Gantt Chart Generation**: Dynamically visualizes the scheduling process.
- **Memory Protection**: Validates and restricts memory access based on predefined limits.
- **Hardware & I/O Protection**: Demonstrates safety checks for hardware resources and disk I/O operations.
- **Performance Metrics**: Calculates Average Waiting Time (AWT), Average Turnaround Time (ATAT), and Average Response Time (ARST).

## Technologies Used

- **Language**: Java
- **GUI Framework**: Java Swing (AWT/Swing)
- **Database**: SQL Server (JDBC)

## Setup & Execution

1. Clone the repository.
2. Ensure you have Microsoft SQL Server installed and configured.
3. Update the `CONNECTION_STRING` in `OS_SIM.java` to match your local SQL Server instance details.
4. Open the project in Apache NetBeans (or your preferred Java IDE) and run the `OS_SIM.java` file.
