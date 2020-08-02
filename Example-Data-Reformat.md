The following data structure is taken from row 1556 of the spreadsheet, for establishment 8217.  Further data is not listed here for privacy reasons.  At the time of the approvals log snapshot, this application had completed its first visit, and was waiting for the 3 month deadline, for another FVL visit.

The contents of the approval row (converted to JSON) are the following:
```
{
    "id": "1556",
    "dateRecieved": "10/28/2019",
    "deadlineFirstContact": "11/11/2019",
    "dateOfFVL1stContact": "11/4/2019",
    "3MonthDeadline": "2/1/2020",
    "6MonthDeadline": "5/8/2020",
    "FVL": "Mxxxxx xxxxxx",
    "FVC": "Axxxxx xxxxxx",
    "Status": "FAP",
    "Due Date": "5/8/2020",
    "CL": 24,
    "Approved Activities": "RSL,RCP, MP, CS",
    "EstablishmentNumber": 8217,
    "EstablishmentName": "S-xxxxxxxxx",
    "Country": "England",
    "Address": "xxxxxxxxx-DT6 3SF",
    "WaitingFor": "FVLToContactFBO"
}
```

The form of data that might be collected via the proposed API would be the following:
```
{
    "application": {
        "id": "xxxx-xxxx-xxxx",
        "establishmentId": 8217,
        "status": "Waiting for FVL to Contact FBO"
    },

    "events": [
        {
            "type": "FBO Submitted Application",
            "createdOn": "2019-10-28"
        }, 
        {
            "type": "Financial Background Checks",
            "createdOn": "2019-10-28",
            "completedOn": "2019-11-01"
        },
        {
            "type": "FVL Assigned",
            "createdOn": "2019-11-01",
            "fvl": "Mxxxxx xxxxxx"
        },
        {
            "type": "FVC Assigned",
            "createdOn": "2019-11-01",
            "fvc": "Axxxxx xxxxxx"
        },
        {
            "type": "FVL to FBO First Contact",
            "dueBy": "2019-11-11",
            "completedOn": "2019-11-04",
            "assignedTo": "Mxxxxx xxxxxx"
        },
        {
            "type": "FVL First Visit",
            "completedOn": "2019-11-04",
            "scheduledFor": "2019-11-04",
            "assignedTo": "Mxxxxx xxxxxx"
        },
        {
            "type": "FVL Report Due",
            "completedOn": "2019-11-08",
            "dueBy": "2019-11-14",
            "assignedTo": "Mxxxxx xxxxxx"
        },
        {
            "type": "3 Month Deadline",
            "dueBy": "2020-02-01",
            "assignedTo": "Mxxxxx xxxxxx",
            "scheduledFor": null
        },
        {
            "type": "6 Month Deadline",
            "dueBy": "2020-05-08",
            "assignedTo": "Mxxxxx xxxxxx",
            "scheduledFor": null
        }
    ]
}
```

There are several benefits from this new structure.  First, the next task that is due (the 3 month visit), could be easily flagged or notified on by filtering on tasks assigned to the FVL, due within a certain time-frame, that are incomplete.  Automated reminders could be set based on this data.

Second, an exact view of the data at each point in time can be gathered, when every task was created, assigned and completed.

Third, reporting on SLAs becomes trivial, as it is easy to see that the FVL to FBO first contact, and the report, were both completed well within their allocated times.  Again, reminders and report generation could easily be automated from this data.