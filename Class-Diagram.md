```mermaid
classDiagram
    Company --> Site : - Sites List Site
    Company --> DailyFlightReport: - DailyFlightReports List DailyFlightReport
    DailyFlightReport --> Flight : - Flights List Flight
    Flight --> Site : - Site To \n- Site From \n- Site list Via
    DailyUpdate --> NoFlightReport : - NoFlightReport? NoFlightReport
    NoFlightReport --> Maintenance : - Maintenance Maintenance
    NoFlightReport --> BaseAndEquipment : - BaseAndEquipment BaseAndEquipment 
    DailyFlightReport --> DailyUpdate : - DailyUpdate DailyUpdate
    DailyFlightReport --> Helicopter : - Helicopters list Helicopter
    Site --> SiteType : - SiteType SiteType
    Site --> Location : - Locations list Location
    Flight --> DelayCode : - DelayCodes List DelayCode
    Location --> LocationType : - LocationType LocationType
    

    class Company {
        -Long Id
        -String Name
    }

    class Site {
        -Long Id
        -String Name
        -Boolean Landable
        -JSON PoligonGeo %% Area maybe? 
    }

    class Location {
        -Long Id
        -String Shortcode
        -Double Longitude
        -Double Latitude
    }

    class SiteType {
        Windfarm
        Rig
    }

    class LocationType {
        <<enumeration>>
        InstallationVessel
        OffShoreShip
        Airport
        Heliport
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

    class BaseAndEquipment {
        -Long Id
        -String Note
    }

    class Helicopter {
        -Long Id
        -String ICAOnumber
        -String Registration  %% tailnumber
        -String model
    }
```