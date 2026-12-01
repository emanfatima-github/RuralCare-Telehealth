# RuralCare – User Flow

## Patient Consultation Request Flow

The following flow describes how a patient uses RuralCare to submit a consultation request and receive a response.

```mermaid
flowchart TD
    A([Start]) --> B[Open RuralCare]
    B --> C[View Home Screen]
    C --> D[Select Patient]
    D --> E[Select Request Consultation]
    E --> F[Choose Input Method]
    F --> G[Select Icons or Pictures]
    F --> H[Record Voice Message]
    G --> I[Review Information]
    H --> I
    I --> J[Submit Request]
    J --> K{Internet Available?}
    K -->|Yes| L[Send Request to Server]
    K -->|No| M[Save Request Locally]
    M --> N[Wait for Internet Connection]
    N --> L
    L --> O[Show Request Status]
    O --> P[Doctor Reviews Request]
    P --> Q[Doctor Sends Response]
    Q --> R[Patient Views Response]
    R --> S([End])
```

## Explanation

1. The patient opens RuralCare and selects the patient interface.
2. The patient starts a consultation request.
3. The patient provides information using icons, pictures, or voice recording.
4. The patient reviews and submits the request.
5. If internet is available, the request is sent to the server.
6. If internet is unavailable, the request is saved locally and sent after connectivity returns.
7. The doctor reviews the request and sends a response.
8. The patient views the response through the application.

## Conclusion

This user flow provides a clear sequence of actions for the main RuralCare consultation process. It will guide the application screens and navigation design.
