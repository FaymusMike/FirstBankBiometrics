
# BioVerify — Biometric Authentication & Identity Verification Prototype

<p align="center">
  <img src="https://img.shields.io/badge/Project-Biometric%20Identity%20Prototype-176B87?style=for-the-badge" alt="Project type" />
  <img src="https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Firebase-Authentication%20%7C%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  <img src="https://img.shields.io/badge/Face%20Recognition-face--api.js-0A7EA4?style=for-the-badge" alt="Face recognition" />
</p>

<p align="center">
  <strong>An experimental identity verification application exploring camera-based facial recognition, customer enrollment and biometric record management.</strong>
</p>

<p align="center">
  <a href="https://firstbiometricprototype.netlify.app/">Live Demo</a> •
  <a href="https://github.com/FaymusMike/FirstBankBiometrics">Source Code</a> •
  <a href="https://www.linkedin.com/in/michael-adedeji-fayoyiwa/">Connect with the Developer</a>
</p>

---

## Overview

BioVerify is an independently developed biometric identity verification prototype designed to explore how facial recognition technology can support customer enrollment and identity verification workflows.

The application brings together browser-based camera access, facial feature extraction, facial descriptor comparison and Firebase-backed customer record management.

The central idea is to demonstrate a digital identity workflow in which an authorized operator can enroll a customer, capture facial information and subsequently attempt to verify that customer's identity against an existing record.

Rather than treating biometric verification as just another login form, the project explores the interaction between identity records, camera permissions, facial data processing and administrative record management.

> **Project identity:** BioVerify is an independent development prototype. It is not an official FirstBank application, banking product, or representation of any bank's internal technology.

## The Problem It Explores

Traditional identity verification workflows may involve manual record checking, repeated entry of customer information and physical identity documents.

This prototype explores a possible digital workflow that could make identity enrollment and verification more structured.

It demonstrates how a web application can combine:

- Customer information capture.
- Camera-based facial image acquisition.
- Facial feature extraction.
- Storage and retrieval of customer records.
- Comparison of newly captured facial information with previously enrolled records.
- Administrative management of enrolled identities.

These capabilities are presented as an experimental implementation, not as proof of production-grade identity assurance.

## Key Features

### 1. Customer Enrollment

The enrollment workflow allows an operator to provide customer information, including:

- Customer identification number.
- Full name.
- Address.
- Phone number.

The application provides a camera interface for capturing a facial image and preparing the captured information for enrollment.

### 2. Camera-Based Facial Capture

The application uses the browser's `getUserMedia()` interface to request camera access.

The captured video frame is drawn onto a canvas, allowing the application to process the image before preparing the facial information for storage.

Camera access is initiated through the application's controls rather than being presented as an automatic background process.

### 3. Facial Feature Extraction

The project integrates `face-api.js` and locally hosted model files.

The implemented processing workflow uses:

- Tiny Face Detector.
- 68-point facial landmark detection.
- Face recognition descriptor extraction.

Where facial recognition processing is available, the application extracts a facial descriptor and prepares it for comparison with an enrolled record.

A configurable distance threshold is used when comparing facial descriptors.

### 4. Customer Verification

The verification workflow provides a way to retrieve an enrolled customer record and compare a newly captured facial representation with stored facial information.

This demonstrates the basic structure of a one-to-one facial verification workflow.

Actual reliability will depend on model performance, image quality, lighting, camera quality and the security of the complete implementation.

### 5. Firebase Authentication

Firebase Authentication is integrated for account registration, login and logout.

The application also checks authentication state when users access protected pages.

### 6. Customer Record Management

Firestore is used for customer records.

The administrative dashboard provides functionality for:

- Viewing enrolled customer records.
- Opening an individual record.
- Re-enrolling a customer.
- Deleting an enrollment.

## Application Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Administrator signs in]
    B --> C[Open dashboard]
    C --> D{Choose operation}
    D -->|New customer| E[Enter customer details]
    E --> F[Request camera access]
    F --> G[Capture facial image]
    G --> H[Extract facial features]
    H --> I[Save customer record]
    D -->|Existing customer| J[Retrieve customer record]
    J --> K[Capture new facial image]
    K --> L[Extract facial descriptor]
    L --> M[Compare descriptors]
    M --> N[Display comparison result]
    I --> O([End])
    N --> O
```

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure and forms |
| CSS3 | Interface styling |
| JavaScript ES Modules | Application logic and browser interaction |
| face-api.js | Face detection, landmarks and facial descriptors |
| Canvas API | Image capture and facial image processing |
| Browser MediaDevices API | Camera access |
| Firebase Authentication | Account authentication |
| Cloud Firestore | Customer record storage |
| Netlify | Static application deployment |

## Project Structure

```text
FirstBankBiometrics/
│
├── index.html
├── dashboard.html
├── enroll.html
├── verify.html
│
├── app.js
├── firebase-config.js
├── styles.css
│
└── models/
    ├── face_recognition_model-weights_manifest.json
    ├── face_landmark_68_model-weights_manifest.json
    ├── tiny_face_detector_model-weights_manifest.json
    └── ...
```

## Running the Project Locally

### Requirements

- A modern browser.
- A local development server.
- A Firebase project configured for Authentication and Firestore.
- Camera access.
- The required face-api.js library and model files.

### Setup

1. Clone the repository:

```bash
git clone https://github.com/FaymusMike/FirstBankBiometrics.git
```

2. Open the project folder:

```bash
cd FirstBankBiometrics
```

3. Configure the Firebase application using your own Firebase project settings.

4. Confirm that the facial recognition library is available and that the model files are accessible from the configured model directory.

5. Start a local server:

```bash
python -m http.server 8000
```

6. Open:

```text
http://localhost:8000
```

Camera access generally requires HTTPS or localhost. A plain HTTP deployment on an arbitrary remote domain may prevent browser camera access.

## Important Security, Privacy & Technical Considerations

This project is an experimental prototype and must not be used as a production banking or identity verification system in its current form.

The following improvements are particularly important:

- **Administrator access control:** The current signup flow automatically creates administrator records for newly registered accounts. This must be replaced with a controlled administrator provisioning process.
- **Firestore security rules:** Database access must be restricted using properly tested authentication and role-based authorization rules.
- **Biometric data protection:** Facial descriptors and facial image data require strict access control, retention policies and secure handling.
- **Consent and transparency:** Users must be informed about biometric data collection, the purpose of processing, storage and deletion arrangements.
- **Liveness detection:** The current implementation does not establish reliable protection against photographs, replay attacks or sophisticated presentation attacks.
- **Verification reliability:** The matching threshold is configurable, but it has not been established through a formal biometric accuracy evaluation.
- **Production architecture:** Sensitive identity operations should be protected by a properly secured backend rather than relying entirely on browser-side logic.

Do not submit real customer biometric information to this demonstration application.

## Potential Future Improvements

- Secure administrator provisioning and granular role permissions.
- Backend-controlled biometric verification.
- Liveness detection and anti-spoofing mechanisms.
- Stronger biometric encryption and key management.
- Audit logging for sensitive administrative operations.
- Consent management and biometric data retention controls.
- Formal verification testing using representative datasets.
- Improved accessibility and mobile camera experience.
- A dedicated API for integration with other identity management systems.

## Project Ownership & Collaboration

BioVerify is an independently developed software project by **Michael Adedeji Fayoyiwa**.

The source code and project design are presented publicly for portfolio demonstration and professional review. Public availability does not automatically grant permission to copy, redistribute, rebrand or commercially deploy the project.

I welcome opportunities to collaborate on further development, improve the architecture, extend the verification workflow or adapt the concept to suitable business requirements.

For permission to reuse or adapt this project, or to discuss collaboration, custom development and improvements, please contact the developer.

If you build on or reference this project with permission, please provide appropriate attribution to the original developer.

## About the Developer

**Michael Adedeji Fayoyiwa**  
Frontend Software Engineer | React.js & JavaScript | AI-Integrated & Security-Focused Web Applications

- GitHub: https://github.com/FaymusMike
- LinkedIn: https://www.linkedin.com/in/michael-adedeji-fayoyiwa/
- Email: fayosmichael@gmail.com

---

<p align="center">
  <strong>Exploring practical applications of web technologies, identity workflows and digital security.</strong>
</p>
