# Distributed Reservation System Project (Python)

## Overview

Build a **network-based reservation system** that ensures atomic and
consistent booking of shared resources under concurrent client requests.

Key requirements: - Custom request--response protocol - Concurrency
control (locking or timestamp-based) - Prevention of double booking -
Server failure handling - Stress testing with multiple concurrent
clients - TCP communication - Implemented in Python

------------------------------------------------------------------------

# Work Division for 3 People

## Person 1 --- Networking (Client--Server Communication)

### Goal

Build the **TCP communication system** that allows clients to send
booking requests to the server.

### Responsibilities

-   Implement the TCP server
-   Implement the client program
-   Design the request--response protocol
-   Handle multiple client connections

### Concepts Used

-   Python `socket`
-   Python `threading`

### Server Responsibilities

-   Open TCP socket
-   Bind to port
-   Listen for connections
-   Accept client connections
-   Spawn a thread for each client
-   Receive requests
-   Send responses

### Example Protocol Commands

Client → Server

    BOOK <resource> <user>
    CANCEL <resource> <user>
    CHECK <resource>
    LIST

Example request:

    BOOK Seat1 Ritesh

Example response:

    SUCCESS Seat1 reserved

### Deliverables

    server.py
    client.py
    protocol documentation

------------------------------------------------------------------------

## Person 2 --- Reservation Logic + Concurrency Control

### Goal

Implement the **core booking system** while preventing double booking.

### Responsibilities

-   Implement reservation data structures
-   Implement locking for concurrency
-   Implement booking logic
-   Process commands received from server

### Concepts Used

-   `threading.Lock`
-   Shared data structures
-   Atomic operations

### Example Reservation Storage

``` python
reservations = {
    "Seat1": None,
    "Seat2": None,
    "Seat3": None
}
```

### Booking Flow

    receive booking request
    acquire lock
    check if resource is available
    reserve if free
    release lock

### Example Locking Logic

``` python
lock = threading.Lock()

with lock:
    if reservations[seat] is None:
        reservations[seat] = user
```

### Features to Implement

    BOOK
    CANCEL
    CHECK
    LIST

### Deliverables

    reservation_manager.py
    locking implementation

------------------------------------------------------------------------

## Person 3 --- Persistence + Failure Handling + Stress Testing

### Goal

Make the system **reliable and testable under heavy load**.

### Responsibilities

-   Save reservations to file
-   Load reservations on server startup
-   Handle server restart recovery
-   Create stress testing script
-   Simulate concurrent clients

### Concepts Used

-   `json`
-   File I/O
-   `threading`

### Example Storage File

    reservations.json

Example content:

``` json
{
 "Seat1": "user123",
 "Seat2": null
}
```

### Server Startup

    load reservations.json

### After Each Booking

    update reservations.json

### Stress Testing

Create a script that simulates many clients.

Example:

    20 clients try booking Seat1 simultaneously

Expected result:

    1 SUCCESS
    19 FAILED

### Deliverables

    stress_test.py
    reservations.json
    logging

------------------------------------------------------------------------

# Final Project Structure

    reservation-system
    │
    ├── server.py
    ├── client.py
    ├── reservation_manager.py
    ├── stress_test.py
    ├── reservations.json
    └── README.md

------------------------------------------------------------------------

# System Workflow

    client → TCP server → reservation manager → storage

------------------------------------------------------------------------

# Recommended Assignment Summary

### Person 1 (Networking)

    server.py
    client.py
    protocol design

### Person 2 (Core Logic)

    reservation_manager.py
    locking
    booking algorithms

### Person 3 (Reliability + Testing)

    file persistence
    server recovery
    stress testing
