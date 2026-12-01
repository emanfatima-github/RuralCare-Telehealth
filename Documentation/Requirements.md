# RuralCare – System Requirements

## 1. Introduction

RuralCare is a low-bandwidth telehealth application designed to make communication between rural patients and healthcare providers easier. It provides a simple, icon-driven interface with voice-based communication options.

## 2. User Stories

### Patient
- As a patient, I want to submit a consultation request so that I can contact a healthcare provider.
- As a patient, I want to use icons and pictures so that I do not have to type long messages.
- As a patient, I want to record a voice message so that I can explain my health concern easily.
- As a patient, I want to check my request status so that I know whether it is pending or answered.
- As a patient, I want my request to be saved when the internet is unavailable so that I can send it later.

### Health Worker
- As a health worker, I want to submit a patient's case so that a doctor can review it.
- As a health worker, I want to view submitted cases so that I can follow their progress.

### Doctor
- As a doctor, I want to review consultation requests so that I can provide a response.
- As a doctor, I want to send a response so that patients can receive medical guidance.

## 3. Functional Requirements

1. The system shall provide a simple patient interface.
2. The system shall allow patients to submit consultation requests.
3. The system shall provide icon- and picture-based input options.
4. The system shall allow patients to record and submit voice messages.
5. The system shall allow health workers to upload patient cases.
6. The system shall allow doctors to view and respond to submitted cases.
7. The system shall allow patients to check request status.
8. The system shall save requests locally when the internet is unavailable and synchronize them when connectivity returns.
9. The system shall provide vaccine and appointment reminders.

## 4. Non-Functional Requirements

### Usability and Accessibility
- The interface should be simple and easy to understand.
- Icons should be clear and understandable.
- The application should minimize the need for typing.
- The interface should support the intended users' language needs.

### Performance
- The application should load with low data usage.
- Important features should work under slow network conditions.
- The application should support offline access to essential features.

### Privacy and Security
- Patient information should be protected.
- Only authorized users should access patient cases.
- Communication and stored data should be handled securely.

### Reliability
- Requests should not be lost when connectivity is interrupted.
- The system should show whether a request is pending, saved, or sent.

## 5. Priority of Features

| Priority | Features |
|---|---|
| High | Consultation requests, voice messages, simple icon-based interface, doctor responses |
| Medium | Offline request saving, request status, health-worker case submission |
| Low | Vaccine reminders, appointment reminders |

## 6. Conclusion

These requirements define the main features and quality expectations of RuralCare. They will guide the application's design, development, and testing.
