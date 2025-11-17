# Practical-4: Alarm Application using Foreground Service (Kotlin)

## AIM
Create an Android app that allows users to set an alarm and uses a Foreground Service with a BroadcastReceiver to trigger the alarm at the selected time.

---

## DESCRIPTION
This application lets the user choose a time for an alarm.  
When the time is reached, a Foreground Service starts and:

- Shows a high-priority notification  
- Plays a looping alarm sound using MediaPlayer  
- Keeps running until cancelled  

It demonstrates AlarmManager, BroadcastReceiver, Foreground Service, PendingIntent, NotificationChannel and MediaPlayer.

---

## FEATURES
- Select alarm time using TimePicker  
- Displays selected time  
- Cancel alarm button stops sound + removes alarm  

---

## HIGH-LEVEL FLOW

### MainActivity
- Opens TimePicker  
- Sets exact alarm  
- Creates PendingIntent  
- Sends broadcast  

### AlarmBroadcastReceiver
- Receives alarm time  
- Starts Foreground Service  

### AlarmService
- Shows notification  
- Plays alarm tone in loop  
- Stops when cancelled  

---

## PERMISSIONS
- SCHEDULE_EXACT_ALARM  
- POST_NOTIFICATIONS  
- WAKE_LOCK (optional)  

Android 12+ → Exact Alarms permission may need manual allow  
Android 13+ → Notification permission needed  

---

## OUTPUT

### Screenshot 1  
<img src="https://drive.google.com/uc?export=view&id=1ctlJuSnAWbM7T39yhS_-mU4KgBuC2U2y" width="300"/>

### Screenshot 2  
<img src="https://drive.google.com/uc?export=view&id=1l_NpAEfU_HkeUA4JRsxaGAi1BDsKBKm5" width="300"/>

### Screenshot 3  
<img src="https://drive.google.com/uc?export=view&id=1ZxAVf2JDN7eh3Jai7mb6gfmbo_UvFNtn" width="300"/>

---
