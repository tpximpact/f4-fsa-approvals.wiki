The proposed statuses from the workflow diagrams are the following:

* Enquiring:
* Applied
* Application Withdrawn
* Refused
* Appealing
* Conditionally Approved
* Extended Conditionally Approved
* Fully Approved
* Conditionally Approved - Under Review
* Extended Conditionally Approved - Under Review
* Fully Approved - Under Review
* Surrendered
* Suspended
* Withdrawn
* Change Requested

Some of these statuses warrant more internal 'tasks/events' than others.  For example, **Applied** contains a wide variety of work such as background checks and FVL visits.

The following pseudocode illustrates how a change to an event could trigger a status change.  This does not necessarily mean that this process would **have** to be automated, as if all required information is surfaced easily, the human decision of changing a status would not generate a significant amount of work.

```
when an event is completed for an application
  check to see if the event is one that can trigger a status change
  for that potential status change, check to see if all other required events are completed
  if they are all completed
    change the status
```

One complexity in automation will come from the fact that events are repeated in a different context.  For example, an FVL will visit multiple times, triggering the same workflow.