# Stop-and-Wait Reliable File Transfer Protocol

A custom implementation of a **Stop-and-Wait reliable data transfer protocol over UDP**, including a sender, receiver, and network emulator for simulating packet loss. This project demonstrates **network protocol design, fault tolerance, and distributed systems testing**.

> 📩 **Source Code Access:**
> **Please email andy.bukovcan@uwaterloo.ca to access the code.**

---

## Overview

This project implements a full **reliable transport protocol** on top of UDP, similar to TCP’s reliability mechanisms.

It guarantees:

* Reliable delivery
* In-order packet transmission
* Retransmission on packet loss
* Clean termination using explicit end-of-transmission signaling

---

## System Components

* **Sender** – Reads a file, segments it into packets, assigns sequence numbers, transmits one packet at a time, and retransmits on timeout.
* **Receiver** – Receives packets, reconstructs the file, sends acknowledgements, and handles clean session termination.
* **Network Emulator** – Simulates real network conditions by probabilistically dropping packets to validate protocol correctness.

---

## Technical Highlights

* Implemented **Stop-and-Wait ARQ** with sequence numbers and ACK-based flow control
* Designed **timeout + retransmission logic** for fault tolerance
* Built a **UDP-based network emulator** with configurable packet loss
* Added detailed logging for debugging and validation

---
