
## 1. APFS Submission Reminder Letter Submitted

```js
const event = {
  meta: {
    event: "fm:apfs-notification",
    operation: "create",
    timestamp: "2026-04-29T01:54:48.196Z",
  },
  data: {
    attributes: {
      senderSystem: "M6",
      recipient: {
        userId: "PTL", // Three characters
        email: "PTC@test.com",
      },
      notificationData: {
        type: "APFS_SUBMISSION_REMINDER_LETTER_SUBMITTED",
        title: "FYA | APFS Submission Reminder Letter Submitted",
      },
      context: {
        projectNumber: "E-052308-001",
        projectName: "Test Project",
        fiscalYear: "2026",
      },
      redirection: {
        webUrl:
          "https://dev.m6.sovops.adb.org/projects/E-052308-001/apfs/submission-review-monitoring",
      },
    },
  },
}
```
![[Pasted image 20260521170200.png]]

## 2. APFS Submission Reminder to EA/IA

```js
const event = {
  meta: {
    event: "fm:apfs-notification",
    operation: "create",
    timestamp: "2026-04-29T01:54:48.196Z",
  },
  data: {
    attributes: {
      senderSystem: "M6",
    },
    recipient: {
      userId: "PTL", // Three characters
      email: "PTL@test.com",
    },
    notificationData: {
      type: "APFS_SUBMISSION_REMINDER_TO_EA_IA",
      title: "FYA | APFS Submission Reminder to EA/IA",
    },
    context: {
      projectNumber: "E-052308-001",
      projectName: "Test Project",
      fiscalYear: "2026",
    },
    redirection: {
      webUrl:
        "https://dev.m6.sovops.adb.org/projects/E-052308-001/apfs/submission-review-monitoring",
    },
  },
}
```
![[Pasted image 20260521170503.png]]

## 3. Reminder for APFS Submission

```js
const event = {
  meta: {
    event: "fm:apfs-notification",
    operation: "create",
    timestamp: "2026-04-29T01:54:48.196Z",
  },
  data: {
    attributes: {
      senderSystem: "M6",
    },
    recipient: {
      userId: "PTL", // three characters
      email: "PTL@test.com",
    },
    notificationData: {
      type: "APFS_REMINDER_FOR_APFS_SUBMISSION",
      title: "FYA | APFS Reminder for APFS Submission",
    },
    context: {
      projectNumber: "E-052308-001",
      projectName: "Test Project",
      fiscalYear: "2026",
      dueDate: 1774280372
    },
    redirection: {
      webUrl:
        "https://dev.m6.sovops.adb.org/projects/E-052308-001/apfs/submission-review-monitoring",
    },
  },
}
```
![[Pasted image 20260521170745.png]]

## 4. Additional Documents Requested

```js
const event = {
  meta: {
    event: "fm:apfs-notification",
    operation: "create",
    timestamp: "2026-04-29T01:54:48.196Z",
  },
  data: {
    attributes: {
      senderSystem: "M6",
      recipient: {
        userId: "PTL", // three characters
        email: "PTL@test.com",
      },
      notificationData: {
        type: "APFS_ADDITIONAL_DOCUMENT_REQUEST",
        title: "Additional Documents Requested",
      },
      context: {
        projectNumber: "E-052308-001",
        projectName: "Test Project",
        fiscalYear: "2026",
      },
      redirection: {
        webUrl:
          "https://dev.m6.sovops.adb.org/projects/E-052308-001/apfs/submission-review-monitoring",
      },
    },
  },
}

```

![[Pasted image 20260521171019.png]]

## 5. APFS Resubmission Requested

```js
const event = {
  meta: {
    event: "fm:apfs-notification",
    operation: "create",
    timestamp: "2026-04-29T01:54:48.196Z",
  },
  data: {
    attributes: {
      senderSystem: "M6",
      recipient: {
        userId: "PTL", // three characters
        email: "PTL@test.com",
      },
      notificationData: {
        type: "APFS_RESUBMISSION_REQUESTED",
        title: "APFS Resubmission Requested",
      },
      context: {
        projectNumber: "E-052308-001",
        projectName: "Test Project",
        fiscalYear: "2026",
        dueDate: 1774280372
      },
      redirection: {
        webUrl:
          "https://dev.m6.sovops.adb.org/projects/E-052308-001/apfs/submission-review-monitoring",
      },
    },
  },
}
```

![[Pasted image 20260521171232.png]]

## 6. APFS Letter Approval
```js
const event = {
  meta: {
    event: "fm:apfs-notification",
    operation: "create",
    timestamp: "2026-04-29T01:54:48.196Z",
  },
  data: {
    attributes: {
      senderSystem: "M6",
      recipient: {
        userId: "PTL", // three characters
        email: "PTL@test.com",
      },
      notificationData: {
        type: "APFS_LETTER_APPROVAL",
        title: "FYA | APFS Letter Approval",
      },
      context: {
        projectNumber: "E-052308-001",
        projectName: "Test Project",
        fiscalYear: "2026",
      },
      redirection: {
        webUrl:
          "https://dev.m6.sovops.adb.org/projects/E-052308-001/apfs/submission-review-monitoring",
      },
    },
  },
}

```
![[Pasted image 20260522113227.png]]

## 7. APFS Deferral Request for Review
```js
const event = {
  meta: {
    event: "fm:apfs-notification",
    operation: "create",
    timestamp: "2026-04-29T01:54:48.196Z",
  },
  data: {
    attributes: {
      senderSystem: "M6",
      recipient: {
        userId: "PTL", // three characters
        email: "PTL@test.com",
      },
      notificationData: {
        type: "APFS_DEFERMENT_SUBMITTED_FOR_APPROVAL",
        title: "APFS Deferment Submitted for Approval",
      },
      context: {
        projectNumber: "E-052308-001",
        projectName: "Test Project",
        fiscalYear: "2026",
        submittedAt: 1774280372
      },
      redirection: {
        webUrl:
          "https://dev.m6.sovops.adb.org/projects/E-052308-001/apfs/submission-review-monitoring",
      },
    },
  },
}
```
![[Pasted image 20260522120202.png]]

1. 
2. New due date for the document submission.
