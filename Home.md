Welcome to the SIMULTAN.Documentation Wiki!

The Simultan New UI is released! [[Release Log|Release_Log]]


Find the first steps about it under
- [[First steps|New-User-Interface----Get-Started!]]
- [[Neues Projekt|Ein-neues-Projekt-starten---Component-Builder]]
- [[Short Cuts|Short-Cuts]]
- [[Anlagen . Nutzung . Anforderungen . Mapping]]
- [[Netzanalyse]]
- [[GeoReferencing|GeoReferencing]]
- [[Aggregate|Aggregate]]
- [[Taxonomies|Taxonomies]]
- [[JSONExporter|JSONExporter]]

Developers:
- [[Plugins|PluginsDev]]

External Tools
- [[Electrical Grid Simulation|ElectricalGridSimulation]]
- [[Cooling Network Simulation Files|CoolingNetworkFiles]]



***

```

Basic setup of Building

 Surroundings

   geographic coordinate system
     Reference Ellipsoid

   Objects
   Protected Trees
   Streets

   Outdoor Air Quality
   Outdoor Noise
   Ground Water
   Flood Risk

   Nearby Weather Stations
     Wien Hohe Warte
       geographical longitude  (Längengrad)
       geographical latitude   (Breitengrad) 
       geographic altitude  (Seehöhe)

     Measurement Setup

       Sourrounding
       Sensors  
         Air Temperature
         Humidity
         Air Pressure
         Radiation
           Solar Direct  
           Global and Diffuse Sky
           Total and Long-Wave Radiation
           Daylight 

         Surface Wind

         Precipitation 
         Skytemperature

         Clouds

         Upper Wind
         




     Donaufeld

     BOKU


   
 Property
   Identification
     Katastralgemeinde
     Einlagenkennzahl
     Adresses


   Building regulations

   Infrastructure
     Electricity
     Gas
     District Heating
     District Cooling

   Protected Trees


      
      
 Object A
    Performance
      Economic sustainabilty
      Social sustainabilty
      Environmental sustainabilty

      Thermal Comfort
      Acoustic Comfort
      Visual Comfort

      Energy Need
      Water Need
      Gridload
            
      

    List of RefernceVolumes
       Basement -2
          Zone 0001
          
       Basement -1
          Zone 0002
          
       Ground Floor
          Zone 0003
          
       1st Floor
          Zone 0004
          
       2st Floor
          Zone 0004
          Room 0001
          Room 0002
          Room 0003
          Room 0004

    Allocation of Constructions
       Walls
       Ceilings
       Roofs
       Windows
       Doors
       Stairs

    Constructions
       HomInhomLayered_Walls_Roofs_Ceilings (EN ISO 6946 or measured  xxx)
       Windows and Doors  (EN ISO 10077 or measured EN ISO 12567)
       Curtain Walls (EN ISO 12631 or measured xxx)
       Stairs

    Building Services

      Water
        ColdWater
        HotWater
      Lighting
      Ventilation
      Heating
      Cooling

      Shading
      Building Automation


      Transportation
        Elevators
        Escalators 
        Rolling Belts

      Fire Safety
      Security and Alarm System

      Refrigaration

      Seminar, Meeting Conference Rooms
      Workshops
      Laboratories
      

       

    UsageUnits

      Storage Rooms
        Basement
           Cellar
              REF Zone0001
        Ground Floor (UK)
        1st Floor (UK)
        
      Staircase
      Shaft 

      Apartments
         Ground Floor (UK)
         1st Floor (UK)
             Appartment 0101
                REF Zone0001
                REF Scaleable Profil
          Appartment 0102
                REF Room 0001
                REF Room 0002
                REF Room 0003
                REF AbsProfil

      Retailer

      Restaurant


              
      UsageProfiles

        Appartment _ Scaleable Profils
           Appartment 1Person Absolut Profil
           Appartment 2Person Absolut Profil

        Retailer _ Scaleable Profils
           RetailerTypA Absolut Profil
           RetailerTypB Absolut Profil

     Analysis
         Shading
            Calculation Setup
           
         Outdoor Noise

         Thermal Comfort and Energy Need
            SimulationSetup

            Boundary Conditions
              Attached Building
              Conditioned Appartment
              Unconditioned Appartment

              Ground Temperature
                  Virtual Temperature/Humidity below Slab on Ground
                  Virtual Temperature/Humidity close to Basement Walls




            Results
              Scenario 01
                 Thermal Comfort

                 Room Heating Cooling Load
                 Room Electricity Load

                 Building Heating Cooling Generation Load
                 Building Electricity Generation Load

                 Energy Need

                 GridLoad
                   Electricity
                   Biomass
                   District Heating
                   District Cooling
      
```


Guide to Instruments and Methods of Observation - Measurement of Meteorological Variables 
   https://library.wmo.int/doc_num.php?explnum_id=10616

    

[[License|License]]