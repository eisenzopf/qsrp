# QUIC Signaling and Real-time Protocol – Core Profile  
**draft-QSRP-core-01**

| Field | Value |
|-------|-------|
| **Status** | Working Group Internet-Draft |
| **Intended Status** | Standards Track |
| **Expires** | 2026-07-04 |
| **Updated** | 2026-01-04 |

## 1  Introduction
QSRP-core defines the **minimal interoperable subset** of the QUIC Signaling and Real-time
Protocol.  It unifies real-time signalling, basic text messaging, voice/video sessions,
and secure media setup over a *single QUIC connection and UDP port*.

This draft includes the base message types plus a set of **essential extensions** for
voice-first applications (SESSION, SCHEDULE, TRANSCRIPT, BOT, COMMAND, VOICEMAIL).
Additional features (workflow, payment, calendar, forms) are specified in separate extension drafts.

### 1.1  Goals
* **Low latency** – single 0/1-RTT handshake  
* **Security by default** – QUIC v1 (TLS 1.3) mandatory  
* **Developer simplicity** – JSON envelopes; 19 well-defined message types  
* **Voice-first** – real-time ASR/TTS, proactive scheduling, AI agents
* **Extensibility** – capabilities negotiation + IANA registries

## 2  Message Envelope
```jsonc
{
  "QSRP_version": "1.0",
  "seq": 12345678,              // per-device monotonically increasing
  "message_id": "UUIDv4",
  "timestamp": "2025-07-09T12:00:00Z",
  "from": { "user_id": "u-alice", "device_id": "d-alice-mobile" },
  "to":   { "user_id": "u-bob" },
  "type": "MESSAGE",
  "session_id": null,
  "payload": { /* type-specific */ }
}
```
Endpoints **MUST** silently ignore unknown top-level keys.  
If a message's `type` is not recognised the receiver **MUST** reply with
`ERROR 4002 InvalidMessageType`.

### 2.1  Sequence number (`seq`)
`seq` is scoped to the tuple `(user_id,device_id)` and **MUST** start at 1 for each
new REGISTER.  It allows idempotent re-submission and auditing across connection
migration.

## 3  Version & capability negotiation
*QUIC version negotiation occurs at transport level.*  
Immediately after the handshake, each endpoint **MUST** send a `SETTINGS` frame
(ID 0x80f5aa, QSRP-settings) on stream 0 containing:
```jsonc
{
  "supported_qsrp_versions": ["1.0"],
  "supported_extensions": [
      "media-ext/0.1", "messaging-ext/0.1", "voice-ext/0.1"
  ]
}
```
Endpoints choose the highest common version and extension subset.

## 4  Transport
| Aspect | Requirement |
|--------|-------------|
| UDP Port | 4433 (default) |
| Streams | Reliable ordered QUIC streams for signalling (Stream ID 0 for SETTINGS, new bidirectional streams for other messages). |
| Media   | RTP over QUIC Datagrams as per *draft-ietf-avtcore-rtp-over-quic-14*.  Media datagrams **MUST** set the QUIC DATAGRAM flow-ID to the RTP SSRC value. |
| Address validation | Servers **MUST** not process REGISTER until the client's address is validated (RFC 9000 §8). |

## 5  Message Types

### 5.1  Core Types (13)
| Type | Purpose |
|------|---------|
| REGISTER | Authenticate device and announce capabilities |
| PRESENCE | Publish availability |
| INVITE / ACCEPT / REJECT | Session setup |
| END | Terminate session |
| MESSAGE | Basic text / audio / file stub |
| REACTION | Add / remove emoji reaction |
| RECEIPT | Delivery / read acknowledgements |
| KEY_EXCHANGE | SFrame media keys |
| MEDIA_UPDATE | Add / remove track |
| ERROR | Protocol / auth errors |
| SYNC | Multi-device state sync |

### 5.2  Essential Extensions (6)
These types are included in core-01 to support voice-first and AI agent applications.

| Type | Purpose |
|------|---------|
| SESSION | Mid-call control: hold, resume, mute, unmute, recording |
| SCHEDULE | Proactive scheduled messages/calls (check-ins, reminders) |
| TRANSCRIPT | Real-time speech-to-text captions |
| BOT | AI agent registration and management |
| COMMAND | Slash commands and skill invocation |
| VOICEMAIL | Asynchronous voice messages |

Full schemas are provided in Appendix A.

---

## 5.3  Type Specifications

### 5.3.1  SESSION

**Purpose**: Mid-session control actions for active calls.

**`session_id`**: REQUIRED. Must match the active session.

**Payload Schema**:
* **`action`** (string, REQUIRED): The control action:
  * `"hold"` – Place session on hold
  * `"resume"` – Resume from hold
  * `"mute"` – Mute a media stream
  * `"unmute"` – Unmute a media stream
  * `"start_recording"` – Begin recording
  * `"stop_recording"` – End recording
* **`state`** (string, OPTIONAL): Resulting state (e.g., "on_hold", "recording")
* **`target_media_type`** (string, OPTIONAL): For mute/unmute, "audio" or "video"

**Example (Hold Call)**:
```json
{
  "QSRP_version": "1.0",
  "seq": 42,
  "message_id": "d4e5f6g7-h8i9-j0k1-l2m3-n4o5p6q7r8s9",
  "timestamp": "2025-06-01T01:05:00Z",
  "from": { "user_id": "u-alice", "device_id": "d-alice-mobile" },
  "to": { "user_id": "u-bob" },
  "type": "SESSION",
  "session_id": "s-call-alice-bob-123",
  "payload": {
    "action": "hold",
    "state": "on_hold"
  }
}
```

---

### 5.3.2  SCHEDULE

**Purpose**: Server-side scheduling for proactive messages/calls at a future time.

**`session_id`**: null or omitted.

**Payload Schema**:
* **`action`** (string, REQUIRED):
  * `"create_schedule"` – Create a new scheduled item
  * `"update_schedule"` – Modify an existing schedule
  * `"delete_schedule"` – Cancel a scheduled item
  * `"get_schedule"` – Retrieve schedule details
* **`schedule_id`** (string, REQUIRED for update/delete/get): Unique ID for the schedule.
* **`scheduled_message`** (object, REQUIRED for create): Full QSRP message to deliver.
* **`schedule_time`** (string, REQUIRED for create): ISO 8601 timestamp.
* **`recurrence_rule`** (string, OPTIONAL): iCalendar RRULE for recurring schedules.

**Example (Schedule a Check-in)**:
```json
{
  "QSRP_version": "1.0",
  "seq": 15,
  "message_id": "ac8b1a9d-7dc2-4fcf-df8f-7be49da0b12a",
  "timestamp": "2025-06-01T01:50:00Z",
  "from": { "user_id": "u-ada-system", "device_id": "d-server" },
  "to": {},
  "type": "SCHEDULE",
  "session_id": null,
  "payload": {
    "action": "create_schedule",
    "schedule_id": "sched-morning-checkin-001",
    "schedule_time": "2025-06-02T08:00:00Z",
    "recurrence_rule": "FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR",
    "scheduled_message": {
      "QSRP_version": "1.0",
      "message_id": "scheduled-msg-uuid",
      "timestamp": "2025-06-02T08:00:00Z",
      "from": { "user_id": "u-ada", "device_id": "d-server" },
      "to": { "user_id": "u-recipient" },
      "type": "MESSAGE",
      "payload": {
        "message_type": "text",
        "content": "Good morning! Have you taken your medication?"
      }
    }
  }
}
```

---

### 5.3.3  TRANSCRIPT

**Purpose**: Real-time speech-to-text transcription during a session.

**`session_id`**: REQUIRED for session-bound transcripts.

**Payload Schema**:
* **`action`** (string, REQUIRED):
  * `"partial"` – Interim (non-final) ASR result
  * `"final"` – Final committed transcript
  * `"correction"` – Correction to previous transcript
* **`transcript_id`** (string, REQUIRED): Unique ID for this transcript segment.
* **`text`** (string, REQUIRED): The transcribed text.
* **`confidence`** (number, OPTIONAL): ASR confidence score 0.0-1.0.
* **`speaker_id`** (string, OPTIONAL): Identifies the speaker (for multi-party).
* **`start_time_ms`** (integer, OPTIONAL): Offset from session start in milliseconds.
* **`duration_ms`** (integer, OPTIONAL): Duration of the speech segment.
* **`language`** (string, OPTIONAL): BCP-47 language tag (e.g., "en-US").

**Example (Partial Transcript)**:
```json
{
  "QSRP_version": "1.0",
  "seq": 88,
  "message_id": "trans-uuid-001",
  "timestamp": "2025-06-01T08:01:15Z",
  "from": { "user_id": "u-ada-asr", "device_id": "d-server" },
  "to": { "user_id": "u-recipient" },
  "type": "TRANSCRIPT",
  "session_id": "s-checkin-morning-001",
  "payload": {
    "action": "partial",
    "transcript_id": "t-seg-001",
    "text": "Yes, I took them with break",
    "confidence": 0.85,
    "speaker_id": "u-recipient",
    "language": "en-US"
  }
}
```

---

### 5.3.4  BOT

**Purpose**: Register and manage AI agents/bots.

**`session_id`**: null or omitted.

**Payload Schema**:
* **`action`** (string, REQUIRED):
  * `"register"` – Register a new bot
  * `"update"` – Update bot configuration
  * `"unregister"` – Remove a bot
  * `"invoke"` – Trigger a bot action
* **`bot_id`** (string, REQUIRED): Unique bot identifier.
* **`bot_info`** (object, REQUIRED for register/update):
  * **`name`** (string, REQUIRED): Display name
  * **`description`** (string, OPTIONAL): Bot description
  * **`capabilities`** (array of strings, OPTIONAL): Supported intents/skills
  * **`avatar_url`** (string, OPTIONAL): Bot avatar
* **`invoke_payload`** (object, OPTIONAL for invoke): Data for the bot action.

**Example (Register Ada)**:
```json
{
  "QSRP_version": "1.0",
  "seq": 1,
  "message_id": "bot-register-ada",
  "timestamp": "2025-06-01T00:00:00Z",
  "from": { "user_id": "u-system", "device_id": "d-server" },
  "to": {},
  "type": "BOT",
  "session_id": null,
  "payload": {
    "action": "register",
    "bot_id": "b-ada",
    "bot_info": {
      "name": "Ada",
      "description": "Caring virtual assistant for caregiving support",
      "capabilities": ["check-in", "reminder", "medication", "conversation"],
      "avatar_url": "https://example.com/ada-avatar.png"
    }
  }
}
```

---

### 5.3.5  COMMAND

**Purpose**: Slash commands and skill/action invocation.

**`session_id`**: OPTIONAL (can be session-bound or standalone).

**Payload Schema**:
* **`command_type`** (string, REQUIRED):
  * `"slash"` – Slash command (e.g., /remind)
  * `"skill"` – Skill invocation
  * `"action"` – Generic action
* **`command`** (string, REQUIRED): Command identifier (e.g., "remind", "check_hydration").
* **`arguments`** (array of strings, OPTIONAL): Parsed arguments.
* **`raw_text`** (string, OPTIONAL): Full unparsed text after command.
* **`context`** (object, OPTIONAL): Invocation context.
  * **`channel_id`** (string, OPTIONAL)
  * **`recipient_id`** (string, OPTIONAL)
  * **`occurrence_id`** (string, OPTIONAL)
* **`skill_key`** (string, OPTIONAL): For skill invocations, the registered skill key.

**Example (Invoke Skill)**:
```json
{
  "QSRP_version": "1.0",
  "seq": 55,
  "message_id": "cmd-uuid-001",
  "timestamp": "2025-06-01T08:05:00Z",
  "from": { "user_id": "u-ada", "device_id": "d-server" },
  "to": { "user_id": "u-recipient" },
  "type": "COMMAND",
  "session_id": "s-checkin-morning-001",
  "payload": {
    "command_type": "skill",
    "command": "execute",
    "skill_key": "checkin.hydration.v1",
    "context": {
      "recipient_id": "r-martha",
      "occurrence_id": "occ-uuid-001"
    }
  }
}
```

---

### 5.3.6  VOICEMAIL

**Purpose**: Asynchronous voice messages when recipient is unavailable.

**`session_id`**: null or omitted.

**Payload Schema**:
* **`action`** (string, REQUIRED):
  * `"leave"` – Leave a voicemail
  * `"retrieve"` – Retrieve voicemail(s)
  * `"delete"` – Delete a voicemail
  * `"mark_read"` – Mark as listened
* **`voicemail_id`** (string, REQUIRED for retrieve/delete/mark_read): Voicemail ID.
* **`recording_url`** (string, OPTIONAL for leave): URL to audio file.
* **`recording_data`** (string, OPTIONAL for leave): Base64-encoded audio.
* **`transcription`** (string, OPTIONAL): Text transcription of the voicemail.
* **`duration_seconds`** (integer, OPTIONAL): Recording duration.

**Example (Leave Voicemail)**:
```json
{
  "QSRP_version": "1.0",
  "seq": 101,
  "message_id": "vm-uuid-001",
  "timestamp": "2025-06-01T08:15:00Z",
  "from": { "user_id": "u-ada", "device_id": "d-server" },
  "to": { "user_id": "u-recipient" },
  "type": "VOICEMAIL",
  "session_id": null,
  "payload": {
    "action": "leave",
    "voicemail_id": "vm-morning-checkin-001",
    "recording_url": "https://storage.example.com/voicemail/vm-001.opus",
    "transcription": "Hi Martha, this is Ada. I tried to reach you for your morning check-in. Please call back when you can!",
    "duration_seconds": 12
  }
}
```

---

## 5.4  MESSAGE Extensions

The core MESSAGE type supports an optional `kind` field for extended content types:

| kind | Direction | Purpose |
|------|-----------|---------|
| `"text"` | Both | Default text message |
| `"audio"` | Client→Server | Raw audio chunks (microphone) |
| `"audio_out"` | Server→Client | TTS audio output |
| `"transcript"` | Server→Client | ASR text (alternative to TRANSCRIPT) |
| `"prompt"` | Server→Client | Text for TTS synthesis |
| `"command"` | Server→Client | UI commands (show_modal, play_chime) |
| `"state"` | Server→Client | Session state updates |

**Audio Payload**:
```json
{
  "message_type": "audio",
  "kind": "audio",
  "format": "pcm16_16k",
  "data": "base64-encoded-audio-bytes"
}
```

**Command Payload**:
```json
{
  "message_type": "command",
  "kind": "command",
  "name": "incoming_checkin",
  "data": {
    "occurrence_id": "occ-uuid",
    "plan_title": "Morning Medication"
  }
}
```

---

## 6  Security
* Transport encryption: QUIC v1 (TLS 1.3) mandatory  
* Media E2EE: SFrame RFC 9605; `KEY_EXCHANGE` payload carries base64-encoded key IDs.  
* Messaging E2EE is **out of scope** for core – see messaging-ext.
* Voicemail recordings SHOULD be encrypted at rest.
* TRANSCRIPT data SHOULD be treated as sensitive (contains speech content).

## 7  Extensibility & Registries
This draft establishes:
* **QSRP Message Type Registry** – values 0x0000-0x0FFF reserved for core
* **QSRP Error Code Registry**
* **QSRP Settings Parameters Registry**
* **QSRP MESSAGE Kind Registry** – for extended MESSAGE payloads

Extension drafts use code-points >= 0x1000.

### 7.1  Registered Extensions
| Extension | Code Range | Purpose |
|-----------|------------|---------|
| `voice-ext/0.1` | 0x1000-0x10FF | Voice session control |
| `schedule-ext/0.1` | 0x1100-0x11FF | Proactive scheduling |
| `agent-ext/0.1` | 0x1200-0x12FF | AI agents and bots |

---

## 8  Error Codes

| Code | Name | Description |
|------|------|-------------|
| 4000 | BadRequest | Malformed message |
| 4001 | Unauthorized | Invalid/missing auth |
| 4002 | InvalidMessageType | Unknown `type` field |
| 4003 | SessionNotFound | Unknown session_id |
| 4004 | PermissionDenied | Not allowed for this resource |
| 4005 | RateLimited | Too many requests |
| 4006 | SeqOutOfOrder | Sequence number gap detected |
| 5000 | InternalError | Server error |
| 5001 | ServiceUnavailable | Service temporarily down |

---

_Full JSON Schemas are provided in Appendix A (QSRP-core-00-appendixA.md)._
