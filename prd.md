# DevLog -- Product Requirements Document (PRD)

## Product Name

**DevLog -- Developer Work Logging for Jira inside VS Code**

------------------------------------------------------------------------

# 1. Overview

DevLog is a **VS Code extension that helps developers track, summarize,
and post their work updates to Jira directly from their development
environment**.

It reduces the friction developers face when updating Jira tickets by
automatically collecting information from Git commits and presenting it
in a structured workspace inside VS Code.

Developers can:

-   View assigned Jira tickets
-   Track work done via commits
-   Add notes about ongoing work
-   Generate structured updates
-   Post comments and attachments to Jira

The goal is to **remove the need to switch between IDE and Jira**,
making work logging faster and more accurate.

------------------------------------------------------------------------

# 2. Problem Statement

Developers frequently struggle with maintaining accurate Jira updates
because:

## 2.1 Context Switching

Developers must leave their coding environment to update Jira.

Typical workflow today:

    Code → Commit → Open browser → Search ticket → Write update

This interrupts flow and causes friction.

------------------------------------------------------------------------

## 2.2 Forgetting Work Details

Developers often cannot remember everything they worked on during the
day.

Standups frequently involve statements like:

> "I fixed some bugs and worked on the payment module."

This leads to vague updates.

------------------------------------------------------------------------

## 2.3 Poor Work Documentation

Jira comments often contain incomplete or poorly structured
descriptions.

Example:

    Fixed bug
    Refactor
    Minor changes

This reduces visibility for teams and managers.

------------------------------------------------------------------------

## 2.4 Manual Time Tracking

Logging work hours or progress on Jira tickets requires manual effort.

This discourages consistent tracking.

------------------------------------------------------------------------

# 3. Product Vision

DevLog aims to become a **developer-side productivity layer for issue
tracking systems**.

Instead of Jira being a browser-based reporting tool, DevLog brings
ticket management **into the developer workflow**.

The long-term vision:

> DevLog becomes the "GitHub Copilot for work logging".

------------------------------------------------------------------------

# 4. Goals and Success Metrics

## Primary Goals

1.  Reduce time required to update Jira tickets
2.  Improve accuracy of work logs
3.  Reduce context switching for developers

------------------------------------------------------------------------

## Success Metrics

  Metric                               Target
  ------------------------------------ ---------------
  Time to create Jira update           \< 30 seconds
  Adoption among developers            70%+
  Daily active usage                   60%+
  Avg updates generated per user/day   2+

------------------------------------------------------------------------

# 5. Target Users

## Primary Users

Software developers who:

-   Use Jira for issue tracking
-   Use Git for version control
-   Use VS Code as their primary IDE

------------------------------------------------------------------------

## Secondary Users

Engineering managers who want:

-   Better ticket updates
-   Accurate work visibility
-   Easier sprint reporting

------------------------------------------------------------------------

# 6. Core Features (MVP)

## 6.1 Jira Ticket Browser

Developers can view Jira tickets assigned to them directly in VS Code.

### Ticket Retrieval (JQL Examples)

    assignee = currentUser() 
    AND status != Done
    ORDER BY updated DESC

or

    assignee = currentUser() 
    AND updated >= startOfWeek()

------------------------------------------------------------------------

## 6.2 Ticket Workspace Panel

When a ticket is selected, a dedicated workspace panel opens.

Example layout:

    ---------------------------------
    PAY-213  Fix Payment Retry Logic
    ---------------------------------

    Work Activity

    Commits
    ✓ Fix retry bug
    ✓ Add validation

    Files Changed
    paymentService.js
    retryHandler.ts

    ---------------------------------

    Work Update

    What I did
    [text editor]

    What I will do today
    [text editor]

    ---------------------------------

    Attachments
    [Upload Image]

    Mentions
    [@username]

    ---------------------------------

    [Post to Jira]

------------------------------------------------------------------------

## 6.3 Commit-Based Work Detection

DevLog scans Git commits and detects Jira ticket references.

Example commit:

    PAY-213 Fix retry bug

DevLog groups commits under the corresponding ticket.

Example:

    PAY-213

    • Fix retry bug
    • Add validation
    • Improve logging

------------------------------------------------------------------------

## 6.4 Work Summary Generation

DevLog generates readable summaries from commit messages.

Example commits:

    fix retry bug
    add validation
    improve logs

Generated summary:

> Implemented retry handling and validation for payment requests while
> improving error logging.

Users can edit the summary before posting.

------------------------------------------------------------------------

## 6.5 Jira Comment Posting

Developers can post updates directly to Jira.

Supported:

-   Comments
-   Mentions
-   Attachments

Example comment:

    Work completed:

    • Fixed retry logic
    • Added validation
    • Improved logging

    Next:

    • Add integration tests

------------------------------------------------------------------------

## 6.6 Image Attachment

Developers can attach images to Jira comments directly from VS Code.

Supported actions:

    Upload file
    Paste image
    Capture screen

------------------------------------------------------------------------

# 7. Advanced Features (Phase 2)

## 7.1 AI Work Explanation

DevLog analyzes:

-   Git commits
-   Git diffs
-   Changed files

Then generates structured explanations.

Example:

> Implemented retry logic for failed payment requests and added
> validation to prevent duplicate transactions.

------------------------------------------------------------------------

## 7.2 Daily Standup Generator

DevLog generates standup summaries automatically.

Example:

    Yesterday

    PAY-213
    • Fixed retry bug
    • Added validation

    AUTH-88
    • Refactored session timeout

    Today

    • Continue payment improvements

------------------------------------------------------------------------

## 7.3 Context Recovery

When reopening a ticket, DevLog displays:

    Last worked on: 3 days ago

    Files edited
    paymentService.js
    retryHandler.ts

    Last commits
    Fix retry bug
    Add validation

------------------------------------------------------------------------

## 7.4 Ticket Time Tracking

DevLog estimates time spent on a ticket based on commit timestamps.

Example:

    PAY-213
    Time spent: 3h 40m
    Commits: 8
    Files changed: 12

------------------------------------------------------------------------

# 8. Technical Architecture

    VSCode Extension
            │
            ├── Jira API Client
            │
            ├── Git Activity Scanner
            │
            ├── Work Summarization Engine
            │
            └── Ticket Workspace UI

------------------------------------------------------------------------

# 9. Integration Requirements

## Jira API

Required capabilities:

-   Search issues
-   Retrieve issue details
-   Post comments
-   Upload attachments
-   Log work

Authentication:

-   OAuth
-   API Token

------------------------------------------------------------------------

## Git Integration

DevLog reads repository activity using:

    git log
    git diff
    git branch

------------------------------------------------------------------------

# 10. Security Considerations

Sensitive data:

-   Jira API tokens
-   Repository metadata

Security practices:

-   Use VS Code secure storage APIs
-   Avoid external transmission of sensitive data

------------------------------------------------------------------------

# 11. Risks and Challenges

## Commit Quality

Many developers write unclear commit messages.

Mitigation:

-   Allow editing summaries
-   AI summarization

------------------------------------------------------------------------

## Jira Configuration Differences

Organizations often customize Jira workflows.

Mitigation:

-   Configurable settings
-   Customizable JQL queries

------------------------------------------------------------------------

# 12. Roadmap

## Phase 1 -- MVP

Features:

-   Jira ticket browser
-   Git commit detection
-   Ticket workspace panel
-   Comment posting
-   Attachments

Timeline:

**4--6 weeks**

------------------------------------------------------------------------

## Phase 2

Features:

-   AI work summaries
-   Standup generator
-   Context recovery

Timeline:

**4 weeks**

------------------------------------------------------------------------

## Phase 3

Features:

-   Analytics dashboard
-   Productivity insights
-   Team reporting

Timeline:

**6+ weeks**

------------------------------------------------------------------------

# 13. Future Vision

DevLog could evolve into a **developer productivity platform**.

Possible expansions:

-   GitHub integration
-   Linear / Azure DevOps support
-   Developer productivity analytics
-   Sprint reporting automation

------------------------------------------------------------------------

# 14. Expected Impact

## For Developers

-   Faster Jira updates
-   Reduced context switching
-   Better recall of work done

## For Teams

-   Clearer ticket history
-   Improved sprint visibility
-   Better documentation
