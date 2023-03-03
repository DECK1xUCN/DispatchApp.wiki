## Class diagram 
```mermaid
classDiagram
    Company --> Site : + Sites List Site
    Company --> DailyFlightReport: + DailyFlightReports List DailyFlightReport
    DailyFlightReport --> Flight : + Flights List Flight
    Flight --> Site : + Site To \n+ Site From \n+ Site Via
    DailyUpdate --> NoFlightReport : + NoFlightReport? NoFlightReport
    DailyUpdate --> Maintenance : + Maintenances List Maintenance
    DailyFlightReport --> DailyUpdate : + DailyUpdate DailyUpdate
    Site --> SiteTypeEnum : + SiteType SiteTypeEnum
    Flight --> LatecodeEnum : + LateCode? LateCodeEnum

    class Company {
    +String name
    }

    class Site {
    +String name
    +String callsign
    +Boolean langable
    +Double longitude
    +Double latitude
    }

    class SiteTypeEnum {
    <<enumeration>>
    Windmill
    Rig
    Airport
    }

    class DailyFlightReport {
    +DateTime date
    +String ACmodel
    +String ACregistration
    +String pilot
    +String hoistOperator
    }

    class Flight {
    +DateTime ETD
    +Int PAX
    +Int Cargo
    +Int HoistCycles
    +String? lateNote
    }

    class LatecodeEnum {
    <<enumeration>>
    A = "Weather"
    B = "PAX late"
    C = "Crew"
    D = "Refueling"
    E = "ATC"
    F = "A/C late"
    G = "Technical"
    H = "Other"
    }

    class DailyUpdate {
    +Boolean flight
    +String baseAndEquipment
    }

    class NoFlightReport {
    +Boolean standdown
    +Boolean weather
    +Boolean crew
    +Boolean technical
    +Boolean other
    +String note
    }

    class Maintenance {
    +Boolean planned
    +Boolean unplanned
    +Int durationMinutes
    }

```