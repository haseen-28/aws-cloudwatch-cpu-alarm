# Incident Report: High CPU on EC2 instance "new server"

## Summary
CloudWatch alarm `ec2-high-cpu` moved to IN ALARM when average CPU utilization
crossed 70%. An alert email was delivered through an SNS topic.

## Timeline (IST, 4 Dec 2026)
- 18:34:05 - Alarm `ec2-high-cpu` created
- 18:34:24 - Alarm state: Insufficient data -> OK
- 18:36:24 - Alarm state: OK -> IN ALARM, SNS notification sent
- 18:51:24 - Instance stopped after testing, alarm moved to Insufficient data

## Impact
CPU reached ~100%. On a real server this could cause slow responses.

## Investigation
1. Received the alarm email from CloudWatch via SNS.
2. Connected to the instance over SSH.
3. Ran `top`: two `stress` processes were using ~100% CPU each.

## Root Cause
Test load generated intentionally with the `stress` tool.

## Resolution
Load test ended and the instance was stopped, so no further CPU data was reported.

## Issue faced during setup
The alarm was not created the first time: the final "Create alarm" button was
not clicked, so the Alarms list showed 0 alarms and no email arrived.
Fixed by recreating the alarm and verifying it in the Alarms list.

## Lessons Learned
- Always verify the alarm exists in the Alarms list after creating it.
- Enter an actual threshold value (placeholder text is not a value).
- Match the alarm to the correct instance ID.

## Prevention / Next steps
- Threshold alarms on CPU, memory and disk
- Auto Scaling for high load
- Process-level monitoring
