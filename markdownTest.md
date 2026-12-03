```mermaid
classDiagram
    direction LR

    class HelpDesk {
        <<interface>>
        +boolean addAgent(Agent agent)
        +boolean submit(Ticket ticket)
        +int processIntake(int n)
        +boolean add(Ticket ticket)
        +boolean execute(DeskCommand command)
        +boolean undo()
        +boolean redo()
        +boolean canTransition(Status from, Status to)
        +int insertFollowUps()
        +int archiveDone()
        +int totalEffort()
        +String escalationReport()
    }

    class Agent {
        -String name
        -String[] skills
        +equals()
        +hashCode()
        +toString()
        +summarisable()
    }

    class DeskCommand {
        <<interface>>
        +execute(HelpDesk desk)
        +undo()
        +String describe()
        +String toString()
    }

    class Status {
        <<enumeration>>
        Open
        In_Progress
        Blocked
        Done
    }

    class Priority {
        <<enumeration>>
        Low
        Medium
        High
        Critical
    }

    class Ticket {
        <<abstract>>
        <<sealed>>
        -int id
        -Priority priority
        -Status status
        -LocalDateTime timePosted
        -String tags
        -Agent agent
        +toString()
        +equals()
        +hashCode()
        +compareTo(Ticket)
        +int effortEstimate()
        +int baseEffort()
        +int effortAdjustment()
    }

    class TicketFilter {
        <<interface>>
        +boolean matches(Ticket ticket)
    }

    class Summarisable {
        <<interface>>
        +String summary()
        +String summary(int limitWords)
        +String label()
    }

    class BugReport {
        <<final>>
        -String bug
        +escalatable()
    }

    class FeatureRequest {
        <<final>>
        -String request
    }

    class Incident {
        <<final>>
        -String incidentSummary
        +escalatable()
    }

    class Escalatable {
        <<interface>>
        +int escalationLevel()
        +void escalate()
        +Boolean needsManager()
        +String label()
        +sortTickets(comparator)
    }

    HelpDesk ..> Agent : Registers
    HelpDesk ..> Ticket : Manages
    HelpDesk ..> DeskCommand : Executes
    HelpDesk ..> Status : Checks

    Ticket --> Agent : Assigned agent
    Ticket --> Status : Has status
    Ticket --> Priority : Has priority

    TicketFilter ..> Ticket : Tests

    Ticket <|-- BugReport
    Ticket <|-- FeatureRequest
    Ticket <|-- Incident

    Agent ..|> Summarisable
    Ticket ..|> Summarisable

    BugReport ..|> Escalatable
    Incident ..|> Escalatable
```
