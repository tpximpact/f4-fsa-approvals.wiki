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

![API Interaction](https://user-images.githubusercontent.com/4345596/89120098-5e036b80-d4ab-11ea-9a95-45139af3d204.jpg)
_Fig 2: The manner in which the approvals team interacts with the API, and what 'API' means_

Given this hypothetical event model, the use of the API by the approvals team can be understood with three simple interactions.  Creation, Updating and Reading of events.  A user might create an event to describe an activity that needs to be done, update it to assign it, update it to complete it, meanwhile reading the events to determine what work they need to be undertaking.

Figure 2 also explains what is meant by **API** in this document.  There is an implicit assumption that core FSA information can be created, updated and read automatically.  Since any activity performed by the approvals team will inherently involve updating various resources, such as marking a 'conditionally approved' establishment as 'fully approved', any digital system would need to be able to interact with those resources on the user's behalf.

This refers to data that is currently held in **E&P**, and the **SIR** system as a whole.  Potential strategies for interacting with this data are discussed later, but for now, this is considered to be available to the approvals team via the hypothetical API.

## Example of API Use

![Example use of API diagram](https://user-images.githubusercontent.com/4345596/89120252-c010a080-d4ac-11ea-9d58-4316c3f78491.jpg)
_Fig 3: An example use of the API to manage a set of activities_

To make it clearer, Figure 3 illustrates how this API could be used to model a set of activities.

### 1
**The FBO submits the application**
```
POST /applications
{
  "createdBy": "Acme Meat Ltd.",
  "formData": {
    ...The form data from the user-facing application
  },
  "documents": {
    "floorPlan": "/path/to/document/in/fileshare"
  }
}

Response
{
  "events": [
  {
    "type": "FBO Submitted Application",
    "createdAt": "2020-08-02"
    "createdBy": "Acme Meat Ltd.",
    "formData": {
      ...The form data from the user-facing application
    },
    "documents": {
      "floorPlan": "/path/to/document/in/fileshare"
    }
  ]
}
```
First, an event is created in the system signifying that a separate system - the user-facing applications system - has finished the application process from an FBO.  The data is handed into this approvals API, so that the exact data from the initial form can be persisted and recalled.

### 2
***It is assigned to an approvals officer***
POST /events
{
  
}