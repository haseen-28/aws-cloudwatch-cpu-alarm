# AWS CloudWatch CPU Alarm with SNS Email Alert

## What I built
- An EC2 Ubuntu instance in ap-south-1 (Mumbai)
- An SNS topic (`cpu-alert-topic`) with a confirmed email subscription
- A CloudWatch alarm (`ec2-high-cpu`): average CPU > 70% for 1 datapoint within 5 minutes
- Notifications for ALARM and OK states

## How I tested
1. SSH into the instance
2. Installed the stress tool: `sudo apt install stress -y`
3. Generated CPU load: `stress --cpu 2 --timeout 900`
4. The alarm went to IN ALARM and I received the email alert

## Screenshots
See the `screenshots` folder:
- `01-alarm-list.png` - alarm and its condition
- `03-alarm-graph.png` - CPU spike crossing the 70% threshold
- `04-alarm-email.png` - email alert received
- `05-alarm-history.png` - state changes with timestamps

## What I learned
- How CloudWatch metrics, alarms and SNS work together
- Verifying that a resource was really created (my first alarm was never created)
- Writing an RCA for an incident

## Incident report
See `RCA.md`.
