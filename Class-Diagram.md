```mermaid
classDiagram
    Company --> Site : - Sites List Site
    Company --> DailyFlightReport: - DailyFlightReports List DailyFlightReport
    DailyFlightReport --> Flight : - Flights List Flight
    Flight --> Site : - Site To \n- Site From \n- Site Via
    DailyUpdate --> NoFlightReport : - NoFlightReport? NoFlightReport
    DailyUpdate --> Maintenance : - Maintenances List Maintenance
    DailyFlightReport --> DailyUpdate : - DailyUpdate DailyUpdate
    Site --> SiteType : - SiteType SiteType
    Flight --> DelayCode : - DelayCodes List DelayCode

    class Company {
        -Long Id
        -String Name
    }

    class Site {
        -Long Id
        -String Name
        -String Callsign
        -Boolean Landable
        -Double Longitude
        -Double Latitude
    }

    class SiteType {
        <<enumeration>>
        Windmill
        Rig
        Airport
    }

    class DailyFlightReport {
        -Long Id
        -DateTime Date
        -String ACmodel
        -String ACregistration
        -String Pilot
        -String HoistOperator
    }

    class Flight {
        -Long Id
        -DateTime ETD
        -Int PAX
        -Int Cargo
        -Int HoistCycles
        -String? LateNote
    }

    class DelayCode {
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
        -Long Id
        -Boolean DidFly
        -String BaseAndEquipment
    }

    class NoFlightReport {
        -Long Id
        -Boolean Standdown
        -Boolean Weather
        -Boolean Crew
        -Boolean Technical
        -Boolean Other
        -String Note
    }

    class Maintenance {
        -Long Id
        -Boolean Planned
        -Boolean Unplanned
        -Int DurationMinutes
    }

```