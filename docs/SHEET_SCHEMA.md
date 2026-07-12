# 📊 Google Sheet Schema

Create a new Google Sheet named `Voice_AI_Receptionist_Bookings` with a single tab (`Sheet1`) using the following header row in row 1:

```
Row_Number	Caller_Name	Caller_Phone	Appointment_Date	Appointment_Time	Call_Summary	Status
```

## Column Reference

| Column | Description | Example |
|---|---|---|
| `Row_Number` | Unique identifier (millisecond timestamp), used as the stable key for updates | `1783835169303` |
| `Caller_Name` | Caller's full name, collected by the Vapi assistant | `Ali Raza` |
| `Caller_Phone` | Callback phone number | `+923001234567` |
| `Appointment_Date` | Requested date (`YYYY-MM-DD`) | `2026-07-15` |
| `Appointment_Time` | Requested time (`HH:MM`, 24-hour) | `16:00` |
| `Call_Summary` | Reason for the call / appointment | `Wants Friday 4pm appointment` |
| `Status` | `Booked` or `Slot Unavailable - Needs Follow-up` | `Booked` |

This structure follows the same `Row_Number`-as-stable-key pattern used across the rest of the BrainTech AI automation portfolio for consistency across projects.
