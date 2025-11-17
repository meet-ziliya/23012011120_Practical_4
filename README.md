# Practical-4: Alarm Application using Foreground Service (Kotlin)

## AIM
Create an Android app that allows users to set an alarm and uses a **Foreground Service** with a **BroadcastReceiver** to trigger the alarm at the selected time.

---

## DESCRIPTION
This application lets the user choose a time for an alarm.  
When the time is reached, a Foreground Service starts and:

- Shows a high-priority notification  
- Plays a looping alarm sound using `MediaPlayer`  
- Keeps running until the user cancels the alarm  

This practical demonstrates the use of:

- AlarmManager  
- BroadcastReceiver  
- Foreground Service  
- NotificationChannel  
- MediaPlayer  
- PendingIntent  
- Runtime permissions  

---

## FEATURES
1. Select alarm time from a TimePicker  
2. Shows the selected time on the screen  
3. Cancel Alarm button stops the sound and clears the alarm  

---

## HIGH-LEVEL FLOW

### MainActivity
- Opens TimePicker dialog  
- Schedules exact alarm using AlarmManager  
- Creates PendingIntent  
- Sends alarm trigger to BroadcastReceiver  

### AlarmBroadcastReceiver
- Receives alarm trigger  
- Starts Foreground Service using `startForegroundService()`  

### AlarmService
- Runs as a Foreground Service  
- Creates NotificationChannel  
- Plays alarm sound in loop  
- Stops when alarm is cancelled  

---

## PERMISSIONS USED
- `SCHEDULE_EXACT_ALARM` (Android 12+)  
- `POST_NOTIFICATIONS` (Android 13+)  
- `WAKE_LOCK` (optional but recommended)

Notes:  
- Android 12+ users may need to enable exact alarms manually  
- Android 13+ needs runtime permission for notifications  

---

## OUTPUT

### Screenshot 1
![Output](https://drive.google.com/uc?export=view&id=1ctlJuSnAWbM7T39yhS_-mU4KgBuC2U2y)

### Screenshot 2
![Output](https://drive.google.com/uc?export=view&id=1l_NpAEfU_HkeUA4JRsxaGAi1BDsKBKm5)

### Screenshot 3
![Output](https://drive.google.com/uc?export=view&id=1ZxAVf2JDN7eh3Jai7mb6gfmbo_UvFNtn)

---
