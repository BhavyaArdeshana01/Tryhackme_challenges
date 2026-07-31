# TryHackMe - Packed Light (Writeup)

> **Room:** Packed Light  
> **Platform:** TryHackMe  
> **Category:** Network Forensics / Wireshark

> **Note:** This writeup is for educational purposes only and does not include the challenge flag.

---

# Objective

The goal of this room is to analyze a **packet capture (PCAP)** file, identify the hidden communication channel, decode the transmitted data, and recover the flag.

---

# Steps

## 1. Open the PCAP File

Download the provided packet capture and open it in **Wireshark**.

---

## 2. Analyze Network Traffic

Go to:

```
Statistics → Conversations
```

or

```
Statistics → Endpoints
```

Identify the IP address communicating most frequently.

The room hint also mentions that traffic is occurring regularly on **port 8080**.

---

## 3. Export HTTP Objects

Navigate to:

```
File → Export Objects → HTTP
```

Export the files.

Among the exported files, an **update.py** file is found.

---

## 4. Inspect the Python Script

Open `update.py`.

The script reveals:

- The malware communicates using HTTP.
- Data is stored inside the **Cookie** header.
- Cookie values are **Base64 encoded**.
- The data is XOR encrypted with a simple key.

---

## 5. Extract Cookie Values

In Wireshark, filter the traffic:

```
http
```

Open the HTTP requests and inspect the **Cookie** header.

You can also extract cookies using **TShark**.

---

## 6. Decode the Data

For each cookie value:

1. Decode from Base64.
2. XOR with the key found in `update.py`.

This reveals the hidden message.

---

## 7. Recover the Flag

Combine the decoded data to reconstruct the complete flag.

Submit the flag to complete the room.

---

# Tools Used

- Wireshark
- TShark
- CyberChef
- Python

---

# Skills Learned

- Packet Analysis
- HTTP Traffic Inspection
- Exporting HTTP Objects
- Base64 Decoding
- XOR Decoding
- Network Forensics

---

# Conclusion

This room demonstrates how attackers can hide data inside normal HTTP traffic. By analyzing the packet capture, exporting HTTP objects, examining the Python script, and decoding the Base64/XOR encoded cookie values, the hidden communication and flag can be recovered.

> Reference: Walkthrough notes based on my analysis of the challenge. :contentReference[oaicite:0]{index=0}
