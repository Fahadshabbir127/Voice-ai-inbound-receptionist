# Google Sheet Schema

Create a Google Sheet named (suggested): `Voice_AI_Receptionist_Bookings`

The sheet must have exactly these 7 columns in Row 1 (headers), on the tab named `Sheet1`:

| Column | Type | Description |
|---|---|---|
| `Row_Number` | Number (timestamp) | Unique stable key, generated via `{{ $now.toMillis() }}` in n8n. Used consistently across all BrainTech AI projects as the identifier for row updates. |
| `Caller_Name` | Text | Full name collected by the voice assistant. |
| `Caller_Phone` | Text | Callback phone number. |
| `Appointment_Date` | Date (YYYY-MM-DD) | Requested appointment date. |
| `Appointment_Time` | Time (HH:MM) | Requested appointment time. |
| `Call_Summary` | Text | Reason for the call / appointment, as summarized by the voice assistant. |
| `Status` | Text | Either `Booked` or `Slot Unavailable - Needs Follow-up`. |

## Paste-ready header row (tab-separated)

```
Row_Number	Caller_Name	Caller_Phone	Appointment_Date	Appointment_Time	Call_Summary	Status
```

Paste this directly into cell `A1` of a blank Google Sheet — it will auto-populate columns A through G.

## Sample row

| Row_Number | Caller_Name | Caller_Phone | Appointment_Date | Appointment_Time | Call_Summary | Status |
|---|---|---|---|---|---|---|
| 1783835169303 | Ali Raza | +923001234567 | 2026-07-15 | 16:00 | Wants Friday 4pm appointment | Booked |
