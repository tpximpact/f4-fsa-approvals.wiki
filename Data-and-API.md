To assist in the understanding of what system is best suited, the following API diagrams illustrate the data interactions of the approvals team.

These provide a hypothetical API that would serve the purposes of the approvals team, and how that data would interact with the wider FSA.  These should not be taken as a proposed system specification for development, only to inform what a system would need to do, and what data stores it would need to interact with.  The difference between the hypothetical architecture and a real one will be mentioned where appropriate.


## Events

![Events Diagram](https://user-images.githubusercontent.com/4345596/89119404-44abf080-d4a6-11ea-8079-4c82a0fb9426.jpg)
_Fig 1: Three types of event that the system should be able to handle_

The word 'event' here means 'a thing that has happened, or needs to happen during an FBOs journey through the approvals team.  At it's most basic, an event is a a marker indicating that something has happened.  An FBO opening a new application is an example of an event.  An FVL visiting an FBO is an event.  A member of the approvals team notifying an FVL that an FBO should be visited is an event.

In a real system, events such as these could be modelled in many different ways.  Perhaps internal (approvals) activities would be modelled as 'Tasks' to contrast them with activities performed by an external user.  An off-the-shelf system will likely already have a model of tasks and work that would be adopted.

No matter what, the core of an event is that it should be possible to determine _what_ was done _when_, corresponding to _Type_ and _Created On_.

In many cases, an event is a marker that something _should_ be done, by a specific individual or team.  The scheduled event captures this, adding information to capture who an event should be done by, when it should be done by, and when it was actually completed.  Some of this information could be empty at points in time.  For example:
* A scheduled event with no assignee is an issue, as it indicates that no one has been assigned to this task.  
* A due by date in the past, with no completed on date indicates that the task has overrun.  
* A completed on date after the due by date indicates that a task was performed late
Capturing this form of data allows for KPIs to be obtained for FSA approval related activities to any level of granularity.

![API Interaction](https://user-images.githubusercontent.com/4345596/89120019-7a52d880-d4aa-11ea-9f01-9cd591f44d48.jpg)
_Fig 2: The manner in which the approvals team interacts with the API_

Given this hypothetical event model, the use of the API by the approvals team can be understood with three simple interactions.  Creation, Updating and Reading of events.  A user might create an event to describe an activity that needs to be done, update it to assign it, update it to complete it, meanwhile reading the events to determine what work they need to be undertaking.