# Employee Onboarding API

MuleSoft 4 application for employee onboarding integration.

## Overview
Automates the employee onboarding process by integrating with HR, Payroll, and Notification systems.

## Architecture
- API-LED Architecture (Experience / Process / System layers)
- MuleSoft Anypoint Platform 4.12.x
- Java 17

## Flows
| Flow | Description |
|------|-------------|
| `employee-onboarding.xml` | Main onboarding orchestration flow |
| `employeee_onboarding_api.xml` | API entry point flow |
| `hr-mock-api.xml` | HR system mock |
| `payroll-mock-api.xml` | Payroll system mock |
| `notification-mock-api.xml` | Notification system mock |

## Prerequisites
- Anypoint Studio 7.x
- Mule Runtime 4.12.2
- Java 17

## How to Run
1. Import project into Anypoint Studio via **File → Import → Anypoint Studio project from File System**
2. Run as **Mule Application**

## Project Info
- **Hackathon**: 2027 Nurture Partner Network (NPN) MuleSoft
- **Organization**: Cognizant
