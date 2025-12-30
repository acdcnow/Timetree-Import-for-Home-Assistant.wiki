---

# Technical Documentation

## 1. Architecture Component Document (ACD)

### 1.1. Introduction

The **TimeTree Calendar Integration** is a custom component for Home Assistant. It bridges the gap between the TimeTree application and Home Assistant's ecosystem, allowing users to visualize their TimeTree schedules directly within their smart home dashboard.

### 1.2. System Overview

The system operates on a polling mechanism. Home Assistant periodically requests data from the TimeTree servers using a reverse-engineered API client. This data is processed and exposed as a `calendar` entity.

**High-Level Data Flow:**
`TimeTree Cloud` ⟷ `TimeTree API Client (Integration)` ⟷ `DataUpdateCoordinator` ⟷ `Calendar Entity` ⟷ `Home Assistant Core`

### 1.3. Key Components

#### 1.3.1. TimeTree API Client (`api.py`)

* **Role:** Acts as the gateway to the external TimeTree service.
* **Responsibility:** Handles authentication (login), session management (cookies), and raw data retrieval (calendars and events). It abstracts the HTTP requests and JSON parsing away from the rest of the integration.

#### 1.3.2. Configuration Flow (`config_flow.py`)

* **Role:** Manages the user setup experience.
* **Responsibility:** Captures user credentials (email/password), validates them via the API client, retrieves available calendars, and allows the user to select which calendar to synchronize.

#### 1.3.3. Data Update Coordinator (`coordinator.py`)

* **Role:** Central state management.
* **Responsibility:** Orchestrates the periodic fetching of data (every 60 minutes). It stores the latest list of events and notifies the entity when new data is available, preventing unnecessary API calls from multiple entities.

#### 1.3.4. Calendar Entity (`calendar.py`)

* **Role:** The Home Assistant representation.
* **Responsibility:** Implements the `CalendarEntity` interface. It reads data from the Coordinator and formats it into `CalendarEvent` objects that the HA frontend can render. It handles the logic for "Next Event" and querying a date range.

### 1.4. External Interfaces

* **TimeTree REST API**: The integration communicates with `https://timetreeapp.com/api/v1`.
* **Authentication Endpoint**: `/auth/email/signin` (PUT).
* **Calendar Endpoint**: `/calendars` (GET).
* **Events Endpoint**: `/calendar/{id}/events/sync` (GET).

---

## 2. Software Design Document (SDD)

### 2.1. Module View

The integration follows the standard Home Assistant custom component structure.

| File | Description |
| --- | --- |
| `__init__.py` | Initializes the integration, sets up the API client, and loads the coordinator. |
| `api.py` | Contains the `TimeTreeApi` class. Logic derived from `timetree-exporter`'s `auth.py` and `calendar.py`. |
| `calendar.py` | Defines `TimeTreeCalendarEntity`. Handles event filtering and sorting. |
| `config_flow.py` | Defines `TimeTreeConfigFlow`. Handles the multi-step setup wizard. |
| `const.py` | Stores constants like `DOMAIN`, `API_BASEURI`, and `API_USER_AGENT`. |
| `coordinator.py` | Defines `TimeTreeCoordinator`. Manages the 60-minute polling loop. |

### 2.2. Class Design

#### 2.2.1. Class: `TimeTreeApi`

* **Methods:**
* `_login()`: Authenticates using Email/Password. Generates a random UUID for the session. Sets the `_session_id` cookie.
* `_get_calendars()`: Fetches metadata for all calendars associated with the account. Filters out deactivated calendars.
* `_get_events(calendar_id)`: Fetches events. Handles pagination (chunking) via recursion if `chunk` is True in the response.
* `parse_event(event_data)`: Static method. Normalizes the JSON response into a dictionary with `datetime` or `date` objects.



#### 2.2.2. Class: `TimeTreeCalendarEntity`

* **Properties:**
* `event`: Returns the next upcoming event.


* **Methods:**
* `async_get_events(start_date, end_date)`: Returns a list of events overlapping with the requested range.
* `_build_calendar_event(data)`: Maps the internal dictionary to the HA `CalendarEvent` object.



### 2.3. Logic & Algorithms

#### 2.3.1. Event Parsing Logic

Events from TimeTree come with Unix timestamps (milliseconds).

* **All-Day Events**: `start_at` and `end_at` are converted to `datetime.date` objects.
* **Timed Events**: `start_at` and `end_at` are converted to `datetime.datetime` objects with timezone info.
This distinction is critical for preventing `TypeError` during comparisons in Python.

#### 2.3.2. Authentication Retry

The API client checks for `401 Unauthorized` responses. If encountered during a fetch, it automatically triggers `_login()` to refresh the session cookie and then retries the original request.

### 2.4. Data Model

**Event Object (Internal Representation)**

```python
{
  "uid": "uuid-string",
  "summary": "Event Title",
  "start": datetime(...) or date(...),
  "end": datetime(...) or date(...),
  "all_day": bool,
  "location": "Location String",
  "description": "Note content",
  "recurrences": ["RRULE:FREQ=WEEKLY;..."]
}

```

### 2.5. Security Considerations

* **Credentials**: Email and Password are stored in Home Assistant's `.storage` directory (standard behavior for config entries).
* **Traffic**: All traffic uses HTTPS to `timetreeapp.com`.
* **Session**: A random UUID is generated for every login session to mimic a distinct device.