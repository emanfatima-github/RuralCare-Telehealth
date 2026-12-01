# RuralCare – System Architecture

## 1. Architecture Overview

RuralCare follows a client-server architecture. The patient and doctor use a mobile-friendly Progressive Web App (PWA). The frontend communicates with the backend through REST APIs. The backend processes requests and stores information in the database.

## 2. System Architecture Diagram

Patient / Health Worker / Doctor
              |
              v
      RuralCare PWA Frontend
              |
       +------+------+
       |             |
       v             v
  Service Worker  IndexedDB
       |             |
       +------+------+
              |
           REST API
              |
              v
     ASP.NET Core Web API
              |
              v
        SQLite Database

## 3. Main Components

### Frontend
Provides the user interface for patients, health workers, and doctors. It supports symptom selection, voice-based consultation requests, and request status.

### Service Worker
Caches essential application files so that the application can open when internet connectivity is unavailable.

### IndexedDB
Temporarily stores consultation requests on the user's device when offline.

### Backend
ASP.NET Core Web API receives requests, processes application logic, and communicates with the database.

### Database
SQLite stores user information, consultation requests, messages, and request statuses.

## 4. Data Flow

1. A patient opens RuralCare through the PWA.
2. The patient selects symptoms and provides a voice message or other information.
3. If internet is available, the request is sent to the backend API.
4. If internet is unavailable, the request is saved locally in IndexedDB as pending.
5. When connectivity returns, the application attempts to synchronize the pending request.
6. The backend stores the request in SQLite.
7. The doctor views the request through the Doctor Dashboard and can provide a response.

## 5. Offline Functionality

RuralCare is designed for areas with limited internet connectivity. Essential application files are cached, and pending consultation requests are stored locally. The application attempts to synchronize pending requests when connectivity returns. The request status should clearly indicate whether it is pending or successfully sent.
