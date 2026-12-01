# RuralCare – Dialog Design and State Transition Network (STN)

## 1. Purpose

The State Transition Network describes how users move between different screens and states of the RuralCare application while submitting a consultation request.

## 2. Application States

- **S1:** Home Screen
- **S2:** Patient Dashboard
- **S3:** Consultation Options
- **S4:** Icon/Picture Input
- **S5:** Voice Recording
- **S6:** Review Request
- **S7:** Submitting Request
- **S8:** Request Saved as Pending
- **S9:** Request Sent
- **S10:** Doctor Response
- **S11:** Request History

## 3. State Transition Diagram

```mermaid
stateDiagram-v2
    [*] --> Home
    Home --> PatientDashboard: Select Patient
    PatientDashboard --> ConsultationOptions: Request Consultation
    ConsultationOptions --> IconPictureInput: Select Icons/Pictures
    ConsultationOptions --> VoiceRecording: Record Voice
    IconPictureInput --> ReviewRequest: Continue
    VoiceRecording --> ReviewRequest: Finish Recording
    ReviewRequest --> Submitting: Submit
    Submitting --> Pending: No Internet
    Submitting --> Sent: Internet Available
    Pending --> Sent: Internet Restored
    Sent --> DoctorResponse: Doctor Replies
    DoctorResponse --> RequestHistory: View History
    RequestHistory --> [*]
```

## 4. Dialog Descriptions

| Current State | User Action | Next State |
|---|---|---|
| Home Screen | Select Patient | Patient Dashboard |
| Patient Dashboard | Request Consultation | Consultation Options |
| Consultation Options | Select icons/pictures | Icon/Picture Input |
| Consultation Options | Record voice | Voice Recording |
| Icon/Picture Input | Continue | Review Request |
| Voice Recording | Finish recording | Review Request |
| Review Request | Submit | Submitting Request |
| Submitting Request | No internet | Pending |
| Submitting Request | Internet available | Sent |
| Pending | Internet restored | Sent |
| Sent | Doctor replies | Doctor Response |
| Doctor Response | View history | Request History |

## 5. Conclusion

The STN defines the main application states and transitions for the consultation process. It will help guide application navigation and implementation.
