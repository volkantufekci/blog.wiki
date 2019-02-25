## What makes a good alert?

* Stop using emails
  * Immediate action required: Send sms, page duty
  * Just awareness needed: Slack
  * Record for diagnostic purposes: Write to log
* Write runbooks
* Arbitrary static thresholds aren't the only way: If I just have an alert "free disk space is under %10" then I'll miss a disc filling up quickly from 11% to 90% in an hour. I need sth like "disk usage has grown 50% overnight". Check out moving avgs, confidence bands, std deviation in Graphite
* Delete and tune alerts: Prevent alert fatigue
* Use maintenance periods
* Attempt self-healing first: Let your monitoring system execute a script instead of notifying someone

## Incident Management

* Incident Commander: Makes decisions. No communication, no investigation, no remediation. Just oversee-supervise the investigation. On call person adopts this role at first, then it may be delegated to someone. 
* Scribe: Write down who's saying what and when, decisions being made. What follow-up items are defined
* Communication Liaison: Communicates status updates to stakeholders
* Subject Matter Experts

[https://response.pagerduty.com/](https://response.pagerduty.com/)