# SOAR-EDR PROJECT

## Overview
This project implements a Security Orchestration, Automation, and Response (SOAR) solution integrated with Endpoint Detection and Response (EDR) capabilities. It leverages **LimaCharlie**, **Tines**, and **Slack** to automate the detection and response to potential cyber threats. The goal is to minimize response time and streamline incident handling using real-time automation.

---

## Workflow Diagram

![Workflow](images/workflow.png)

> **Figure**: Automated incident detection and response workflow using LimaCharlie, Tines, and Slack.

---

## Key Platforms & Technologies

- **LimaCharlie** – Real-time detection and monitoring of host endpoints.
- **Tines** – No-code automation platform for incident orchestration.
- **Slack** – For alert notifications and user interaction during incident response.
- **SquareX (Email)** – Used to receive detection alert emails.

---

## Project Objectives

- **Automated Detection**: Use LimaCharlie to detect potential threats on endpoints.
- **Orchestrated Response**: Automate decision-making and response actions with Tines.
- **Real-Time Alerts**: Send alerts and messages to Slack for immediate action.
- **Reduced MTTR**: Shorten Mean Time To Respond through automation.

---

## Features

- **Real-Time Endpoint Monitoring**
- **Slack Alerts for User Decision**
- **Machine Isolation via LimaCharlie**
- **Automated Messaging Based on Decision Path**

---

## Detection and Response: LaZagne.exe Execution

This workflow is triggered when **LaZagne.exe** is executed on an endpoint, as detected by a LimaCharlie detection rule (see `lazagne_rule.yaml` for details).

- **Trigger**: Execution of LaZagne.exe or command-line patterns that match credential access behavior.
- **Detection Source**: LimaCharlie rule matching process names, hashes, and command-line arguments.
- **Response Flow**:
  1. Detection is sent via **Webhook** to **Tines**.
  2. Tines sends alert details to **Slack** and **Email**.
  3. User receives a **prompt** to decide on isolating the machine with the information of the connection (see `message_details.md`).
    ![Prompt to decide](images/promtp.png)
  4. If "Yes":
     - Tines sends an **HTTP request** to LimaCharlie to isolate the sensor.
     ![Isolate the connection](images/case_yes.png)
     - Tines confirms the **isolation status** and notifies Slack.
     ![Close the connection](images/close_connection.png)
  5. If "No":
     - Slack is notified that the machine was not isolated.
     ![Dont Isolate the connection](images/case_no.png)


### Visual Workflow in Tines
![Tines Workflow](images/tines_workflow.png)
The user reviews alert data, decides on isolation, and LimaCharlie performs the action automatically based on the response.

---

## Prerequisites

- ✅ LimaCharlie Account 
- ✅ Tines Account 
- ✅ Slack Workspace 
- ✅ Virtual Machine with test endpoint 

---

## Repository Structure

```
📂 automated-soc-soar-edr
├── README.md
├── images
└── message_details.md
└── LaZagne.md
└── laZagne_rule.yaml
```
---

## Notes

- The Slack prompt asks the user if the machine should be isolated.
- Tines acts as the control center, managing logic and decision trees.
- LimaCharlie executes machine isolation if approved, and sends confirmation messages.