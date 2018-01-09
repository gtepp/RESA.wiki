The idea behind the RESA is to use a standard detector (e.g., STA/LTA) to find events and then apply a correlation-matching algorithm to identify repeating events. Once a sequence has been identified in progress on a minimum number of stations, an alert notification is sent to specified recipients. 

![RESA Algorithm Diagram](https://github.com/gtepp/RESA/blob/master/RESA_flowchart.png)

## 1) Event Detection (STA/LTA)
The RESA starts by detecting events on the chosen time interval (i.e., how often it runs for real-time). This is currently done with a short-term average/long-term average detector, but it could be replaced by something better.

## 2) Correlation-Matching
Once events have been found, they go through a template-matching step. Since the RESA is initialized without any templates, the first event must become template 1. After that each event is correlated with all existing templates to find the best matching template. If the cross-correlation value exceeds a minimum threshold, then the event is stacked with the template and its onset time is added to the template's event list. If the threshold is not exceeded, the event becomes a new template. To reduce file sizes and keep the run-time low, a maximum number of templates is set. Once the maximum number is reached, the oldest template is removed whenever a new one is added.

After all events have been correlated, all templates are cross-correlated, and any correlating above the threshold are merged - the waveforms are stacked, event lists combined, and now-duplicate templates removed.

## 3) Sequence Determination
The next step is to determine whether any of the templates are a sequence. Sequences are defined as a number of events (N) in some time period (T). Two levels can be set up to send alerts for increases in event rates in addition to sequence starts/ends. The number of events in each template over the preceding T period are counted. If the number is greater than or equal to N, then the template is flagged as having a sequence. Steps 1-3 are performed on each station individually with a station being flagged if at least one of its templates is.

## 4) Send Notification (if applicable)
If the alarm is "off" and at least a minimum number stations have been flagged with a sequence, then the alarm is turned "on" and a text/email notification is sent. The same happens if the alarm is "on" and the number of stations drops below the threshold.
