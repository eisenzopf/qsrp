# Appendix A – Complete JSON Schemas for QSRP-core-01

> **Schema dialect:** JSON Schema Draft 2020-12  
> **Id base:** `https://schemas.qsrp.org/core/1.0/`
> **Updated:** 2026-01-04

All schemas are self-contained; implementations MAY instead split common
`$defs` into separate files and reference them via `$ref`.

---

## A.1  Message Envelope (`envelope.schema.json`)

```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/envelope.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "QSRP Core Message Envelope",
  "type": "object",
  "required": [
    "QSRP_version",
    "seq",
    "message_id",
    "timestamp",
    "from",
    "to",
    "type",
    "payload"
  ],
  "properties": {
    "QSRP_version": { "type": "string", "const": "1.0" },
    "seq":          { "type": "integer", "minimum": 1 },
    "message_id":   { "type": "string", "format": "uuid" },
    "timestamp":    { "type": "string", "format": "date-time" },
    "from":         { "$ref": "#/$defs/endpoint" },
    "to":           { "$ref": "#/$defs/recipient" },
    "type":         { "type": "string" },
    "session_id":   { "type": ["string","null"], "format": "uuid" },
    "payload":      { "type": "object" }
  },
  "additionalProperties": false,

  "$defs": {
    "endpoint": {
      "type": "object",
      "required": ["user_id","device_id"],
      "properties": {
        "user_id":      { "type":"string" },
        "device_id":    { "type":"string" },
        "display_name": { "type":"string" }
      },
      "additionalProperties": false
    },
    "recipient": {
      "type": "object",
      "properties": {
        "user_id":        { "type":["string","null"] },
        "group_id":       { "type":["string","null"] },
        "call_center_id": { "type":["string","null"] },
        "server_id":      { "type":["string","null"] }
      },
      "minProperties": 0,
      "additionalProperties": false
    }
  }
}
```

---

## A.2  Core Message Types

### A.2.1  REGISTER (`register.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/register.schema.json",
  "allOf": [
    { "$ref": "envelope.schema.json" },
    {
      "properties": {
        "type": { "const": "REGISTER" },
        "session_id": { "type": ["null"] },
        "payload": {
          "type": "object",
          "required": ["auth_token","device_info"],
          "properties": {
            "auth_token":      { "type": "string" },
            "device_info": {
              "type": "object",
              "properties": {
                "os":           { "type":"string" },
                "app":          { "type":"string" },
                "device_model": { "type":"string" }
              },
              "additionalProperties": false
            },
            "capabilities": {
              "type": "array",
              "items": { "type":"string" }
            },
            "supports_datagrams": { "type":"boolean" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.2  PRESENCE (`presence.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/presence.schema.json",
  "allOf": [
    { "$ref": "envelope.schema.json" },
    {
      "properties": {
        "type": { "const": "PRESENCE" },
        "payload": {
          "type": "object",
          "required": ["status"],
          "properties": {
            "status": {
              "enum": ["available","away","busy","dnd","offline"]
            },
            "status_message": { "type":"string" },
            "activity": {
              "enum": ["idle","typing","in_call","in_meeting","presenting"]
            },
            "last_active_at": { "type":"string","format":"date-time" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.3  INVITE (`invite.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/invite.schema.json",
  "allOf": [
    { "$ref": "envelope.schema.json" },
    {
      "properties": {
        "type": { "const": "INVITE" },
        "session_id": { "type":"string","format":"uuid" },
        "payload": {
          "type": "object",
          "required": ["media_types"],
          "properties": {
            "media_types": {
              "type":"array",
              "items": { "enum":["audio","video","screenshare"] },
              "minItems": 1
            },
            "codecs": {
              "type":"object",
              "properties": {
                "audio": {
                  "type":"array",
                  "items": { "type":"string" }
                },
                "video": {
                  "type":"array",
                  "items": { "type":"string" }
                }
              },
              "additionalProperties": false
            },
            "sdp_offer":     { "type":"string" },
            "ice_candidates": {
              "type":"array",
              "items": {
                "type":"object",
                "required":["candidate","sdpMid","sdpMLineIndex"],
                "properties":{
                  "candidate":      { "type":"string" },
                  "sdpMid":         { "type":"string" },
                  "sdpMLineIndex":  { "type":"integer","minimum":0 }
                },
                "additionalProperties": false
              }
            },
            "encryption": {
              "type":"array",
              "items": { "enum":["sframe"] }
            },
            "target_group_id": { "type":"string" },
            "purpose":         { "type":"string" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.4  ACCEPT (`accept.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/accept.schema.json",
  "allOf": [
    { "$ref": "envelope.schema.json" },
    {
      "properties": {
        "type": { "const": "ACCEPT" },
        "session_id": { "type":"string","format":"uuid" },
        "payload": {
          "type": "object",
          "properties": {
            "codecs":     { "$ref": "invite.schema.json#/allOf/1/properties/payload/properties/codecs" },
            "sdp_answer": { "type":"string" },
            "ice_candidates": { "$ref": "invite.schema.json#/allOf/1/properties/payload/properties/ice_candidates" },
            "encryption": { "enum":["sframe"] }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.5  REJECT (`reject.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/reject.schema.json",
  "allOf": [
    { "$ref": "envelope.schema.json" },
    {
      "properties": {
        "type": { "const": "REJECT" },
        "session_id": { "type":"string","format":"uuid" },
        "payload": {
          "type": "object",
          "required":["reason"],
          "properties": {
            "reason": {
              "enum":["busy","decline","unavailable","unsupported","error"]
            },
            "detail": { "type":"string" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.6  END (`end.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/end.schema.json",
  "allOf": [
    { "$ref": "envelope.schema.json" },
    {
      "properties": {
        "type": { "const": "END" },
        "session_id": { "type":"string","format":"uuid" },
        "payload": {
          "type":"object",
          "required":["reason"],
          "properties":{
            "reason":{
              "enum":["hangup","completed","timeout","error","declined_media"]
            },
            "detail":{ "type":"string" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.7  MESSAGE (`message.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/message.schema.json",
  "allOf": [
    { "$ref": "envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"MESSAGE" },
        "session_id": { "type":["string","null"] },
        "payload":{
          "type":"object",
          "required":["message_type"],
          "properties":{
            "message_type":{ "enum":["text","audio","file","command","state"] },
            "kind": { "enum":["text","audio","audio_out","transcript","prompt","command","state","file"] },
            "content":{ "type":"string" },
            "format": { "type":"string", "description": "Audio format e.g. pcm16_16k, pcm16_24k, opus" },
            "data": { "type":"string", "description": "Base64 encoded binary data" },
            "name": { "type":"string", "description": "Command name or file name" },
            "thread_id":{ "type":"string" },
            "reply_to_message_id":{ "type":"string","format":"uuid" },
            "ephemeral_ttl":{ "type":"integer","minimum":60 },
            "priority":{ "enum":["urgent","normal","low"] }
          },
          "additionalProperties": true
        }
      }
    }
  ]
}
```

### A.2.8  REACTION (`reaction.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/reaction.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"REACTION" },
        "payload":{
          "type":"object",
          "required":["target_message_id","reaction"],
          "properties":{
            "target_message_id":{ "type":"string","format":"uuid" },
            "reaction":{ "type":"string","minLength":1,"maxLength":4 },
            "action":{ "enum":["add","remove"], "default":"add" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.9  RECEIPT (`receipt.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/receipt.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"RECEIPT" },
        "payload":{
          "type":"object",
          "required":["target_message_id","status"],
          "properties":{
            "target_message_id":{ "type":"string","format":"uuid" },
            "status":{
              "enum":[
                "sent",
                "delivered_to_server",
                "delivered_to_client",
                "read",
                "registered",
                "failed"
              ]
            },
            "detail":{ "type":"string" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.10  KEY_EXCHANGE (`key_exchange.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/key_exchange.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"KEY_EXCHANGE" },
        "session_id":{ "type":"string","format":"uuid" },
        "payload":{
          "type":"object",
          "required":["mechanism","key_material","key_id"],
          "properties":{
            "mechanism":{ "const":"sframe" },
            "key_material":{ "type":"string" },
            "key_id":{ "type":["string","integer"] },
            "cipher_suite":{ "type":"string" },
            "epoch":{ "type":"integer" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.11  MEDIA_UPDATE (`media_update.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/media_update.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"MEDIA_UPDATE" },
        "session_id":{ "type":"string","format":"uuid" },
        "payload":{
          "type":"object",
          "properties":{
            "add_tracks":{
              "type":"array",
              "items":{
                "type":"object",
                "required":["track_id","kind","codec"],
                "properties":{
                  "track_id":{ "type":"string" },
                  "kind":{ "enum":["audio","video","screenshare"] },
                  "codec":{ "type":"string" },
                  "label":{ "type":"string" },
                  "direction":{ "enum":["sendonly","recvonly","sendrecv"] }
                },
                "additionalProperties": false
              }
            },
            "remove_tracks":{
              "type":"array","items":{"type":"string"}
            },
            "update_tracks":{
              "type":"array",
              "items":{
                "type":"object",
                "required":["track_id"],
                "properties":{
                  "track_id":{ "type":"string" },
                  "direction":{ "enum":["sendonly","recvonly","sendrecv"] }
                },
                "additionalProperties": false
              }
            }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.12  ERROR (`error.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/error.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"ERROR" },
        "payload":{
          "type":"object",
          "required":["code","reason"],
          "properties":{
            "code":{ "type":"integer","minimum":4000,"maximum":6999 },
            "reason":{ "type":"string" },
            "detail":{ "type":"string" },
            "target_message_id":{ "type":"string","format":"uuid" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.2.13  SYNC (`sync.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/sync.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"SYNC" },
        "payload":{
          "type":"object",
          "required":["action","device_id","timestamp"],
          "properties":{
            "action":{ "enum":["request","response"] },
            "device_id":{ "type":"string" },
            "timestamp":{ "type":"string","format":"date-time" },
            "data":{ "type":"object" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

---

## A.3  Essential Extension Types

### A.3.1  SESSION (`session.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/session.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"SESSION" },
        "session_id":{ "type":"string","format":"uuid" },
        "payload":{
          "type":"object",
          "required":["action"],
          "properties":{
            "action":{
              "enum":["hold","resume","mute","unmute","start_recording","stop_recording","transfer"]
            },
            "state":{ "type":"string" },
            "target_media_type":{ "enum":["audio","video"] },
            "transfer_to_user_id":{ "type":"string" },
            "stream_id":{ "type":"string" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.3.2  SCHEDULE (`schedule.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/schedule.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"SCHEDULE" },
        "session_id":{ "type":["null"] },
        "payload":{
          "type":"object",
          "required":["action"],
          "properties":{
            "action":{
              "enum":["create_schedule","update_schedule","delete_schedule","get_schedule"]
            },
            "schedule_id":{ "type":"string" },
            "schedule_time":{ "type":"string","format":"date-time" },
            "recurrence_rule":{ "type":"string", "description":"iCalendar RRULE" },
            "scheduled_message":{
              "type":"object",
              "description":"Full QSRP message to deliver at scheduled time"
            }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.3.3  TRANSCRIPT (`transcript.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/transcript.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"TRANSCRIPT" },
        "session_id":{ "type":"string","format":"uuid" },
        "payload":{
          "type":"object",
          "required":["action","transcript_id","text"],
          "properties":{
            "action":{
              "enum":["partial","final","correction"]
            },
            "transcript_id":{ "type":"string" },
            "text":{ "type":"string" },
            "confidence":{ "type":"number","minimum":0,"maximum":1 },
            "speaker_id":{ "type":"string" },
            "start_time_ms":{ "type":"integer","minimum":0 },
            "duration_ms":{ "type":"integer","minimum":0 },
            "language":{ "type":"string", "description":"BCP-47 language tag" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.3.4  BOT (`bot.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/bot.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"BOT" },
        "session_id":{ "type":["null"] },
        "payload":{
          "type":"object",
          "required":["action","bot_id"],
          "properties":{
            "action":{
              "enum":["register","update","unregister","invoke"]
            },
            "bot_id":{ "type":"string" },
            "bot_info":{
              "type":"object",
              "properties":{
                "name":{ "type":"string" },
                "description":{ "type":"string" },
                "capabilities":{ 
                  "type":"array",
                  "items":{ "type":"string" }
                },
                "avatar_url":{ "type":"string","format":"uri" }
              },
              "additionalProperties": false
            },
            "invoke_payload":{ "type":"object" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.3.5  COMMAND (`command.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/command.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"COMMAND" },
        "session_id":{ "type":["string","null"] },
        "payload":{
          "type":"object",
          "required":["command_type","command"],
          "properties":{
            "command_type":{
              "enum":["slash","skill","action","menu","shortcut"]
            },
            "command":{ "type":"string" },
            "arguments":{
              "type":"array",
              "items":{ "type":"string" }
            },
            "raw_text":{ "type":"string" },
            "skill_key":{ "type":"string" },
            "context":{
              "type":"object",
              "properties":{
                "channel_id":{ "type":"string" },
                "recipient_id":{ "type":"string" },
                "occurrence_id":{ "type":"string" },
                "message_id":{ "type":"string" },
                "user_ids":{ "type":"array","items":{ "type":"string" } }
              },
              "additionalProperties": false
            },
            "response_url":{ "type":"string","format":"uri" },
            "trigger_id":{ "type":"string" }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

### A.3.6  VOICEMAIL (`voicemail.schema.json`)
```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/voicemail.schema.json",
  "allOf":[
    { "$ref":"envelope.schema.json" },
    {
      "properties":{
        "type":{ "const":"VOICEMAIL" },
        "session_id":{ "type":["null"] },
        "payload":{
          "type":"object",
          "required":["action"],
          "properties":{
            "action":{
              "enum":["leave","retrieve","delete","mark_read"]
            },
            "voicemail_id":{ "type":"string" },
            "recording_url":{ "type":"string","format":"uri" },
            "recording_data":{ "type":"string", "description":"Base64-encoded audio" },
            "transcription":{ "type":"string" },
            "duration_seconds":{ "type":"integer","minimum":0 }
          },
          "additionalProperties": false
        }
      }
    }
  ]
}
```

---

## A.4  Settings Frame (`settings.schema.json`)

```json
{
  "$id": "https://schemas.qsrp.org/core/1.0/settings.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "QSRP Settings Frame",
  "type": "object",
  "required": ["supported_qsrp_versions"],
  "properties": {
    "supported_qsrp_versions": {
      "type": "array",
      "items": { "type": "string" },
      "minItems": 1
    },
    "supported_extensions": {
      "type": "array",
      "items": { "type": "string" }
    },
    "max_message_size": {
      "type": "integer",
      "minimum": 1024
    },
    "max_audio_bitrate_kbps": {
      "type": "integer"
    },
    "max_video_bitrate_kbps": {
      "type": "integer"
    }
  },
  "additionalProperties": true
}
```

---

> **End of Appendix A**
> 
> **Summary:** 19 message types total
> - 13 Core types: REGISTER, PRESENCE, INVITE, ACCEPT, REJECT, END, MESSAGE, REACTION, RECEIPT, KEY_EXCHANGE, MEDIA_UPDATE, ERROR, SYNC
> - 6 Essential extensions: SESSION, SCHEDULE, TRANSCRIPT, BOT, COMMAND, VOICEMAIL
