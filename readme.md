# MATROLO HOTEL — Elevator Automation System

A C++ console-based elevator management and automation system designed for a hotel environment. The project combines user authentication, role-based access control, dynamic floor and elevator management, automatic elevator selection, passenger tracking, and administrative controls.

---

## Overview

The system simulates an automated hotel elevator infrastructure.

Users authenticate using a PIN and are assigned a role. Based on their role, they receive different levels of access to the elevator system.

The elevator system dynamically creates:

* Hotel floors
* Normal passenger elevators
* A dedicated MASS elevator

The closest available normal elevator can automatically be selected for a destination. The system also tracks passengers and estimated elevator mass.

---

## Features

### 🔐 PIN-Based Authentication

Users authenticate through a PIN stored in:

```text
users.csv
```

Example:

```text
1111,Admin
0000,Users
4444,Vip
4444,Staff
```

The authentication system identifies the user's designation and provides access according to their role.

---

## User Roles

### 👤 Users

Normal users can:

* Use the normal elevator system
* Select a destination
* Use the MASS elevator
* Enter and leave the system

Normal elevators limit passenger capacity to 9 passengers.

---

### 🛠️ Staff

Staff members can use automated elevator selection.

The system:

1. Receives the requested destination.
2. Checks available normal elevators.
3. Calculates the distance from each elevator to the destination.
4. Selects the closest available elevator.
5. Moves the elevator to the destination.
6. Updates passenger count and mass.

---

### ⭐ VIP

VIP users use the same automated elevator-selection system as staff.

The closest available normal elevator is automatically selected for their destination.

---

### 👑 Admin

Administrators have system management access.

Admin functions include:

* Disable an elevator
* Re-enable an elevator
* Add or remove floors
* Change PIN codes for system roles

---

## Elevator System

The elevator infrastructure is implemented using dynamic data structures.

### Floor Representation

Each floor is represented by a doubly linked list node:

```text
FloorNode
    ├── floor_no
    ├── up
    └── down
```

This allows the elevator to move upward and downward through the floor structure.

---

## Elevator Creation

The number of normal elevators is calculated based on the number of floors.

The current system uses approximately:

```text
1 elevator for every 3 floors
```

with a minimum of one normal elevator.

A separate MASS elevator is also created.

Example:

```text
30 Floors
│
├── Normal Elevator 1
├── Normal Elevator 2
├── ...
├── Normal Elevator N
└── MASS Elevator
```

---

## Automatic Elevator Selection

The automated system searches through all available normal elevators and calculates their distance from the requested destination.

Conceptually:

```text
distance =
abs(current_elevator_floor - destination_floor)
```

The elevator with the smallest distance is selected.

The MASS elevator is excluded from normal automatic elevator selection.

---

## Elevator Movement

Elevators can move in two directions.

### Upward Movement

```text
moveup(destination, elevator_id)
```

The elevator follows the linked list upward until it reaches the requested floor.

### Downward Movement

```text
movedown(destination, elevator_id)
```

The elevator follows the linked list downward until it reaches the requested floor.

---

## Passenger Tracking

Normal elevators track:

```text
Passenger Count
Estimated Mass
```

The system calculates estimated mass using:

```text
mass = passengers × 90 kg
```

Normal elevators have a maximum capacity of:

```text
9 passengers
```

The system prevents:

* Negative passenger
