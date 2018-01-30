# React Component Hierarchy

## Functional Component Hierarchy

* Root
    + App
        - NavBar
        - MainPage
        - Footer 
## NavBar

* NavBar
    + Components
        - Become a Host
        - Trips
        -SessionButtonsContainer + SessionButtons
            -State: session
## Session

* SessionFormContainer + SessionForm
    + modals
        - Sign up
        - Sign In
## Spots

* Spots 

    + SpotsIndexContainer + SpotsIndex
        - SpotIndexItem
    + SpotsShowContainer + SpotShow
        - Host
        - Amenities 
        - Review
        - Rental Request
    + SpotFormContainer + SpotForm

## Trips

* Trips

    + UpcomingTrips + TripShow
    + PastTrips + TripsShow
        - Review
## Host

* Host 

    + HostContainer
        - NewShow
        
 

