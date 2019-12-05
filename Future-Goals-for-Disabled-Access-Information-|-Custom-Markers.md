## Custom Marker Purpose/Intent

When discussing ideas during the first sprint on how to display information for locations that have accessibility features, conclusions were made to create custom markers using Info Windows (with Google Maps API) that would allow users to hover over individual locations and see specific features. Because the main feature of the web application is the map displaying accessible locations in an area, we assumed that this would allow us to increase usability and keep the map organized with collapsible custom markers. The idea was to connect the database and display the features and ratings for each location on the custom markers. The original intent was to track the user input in the Google Maps search box, connect that to the database to pull information relevant to that searched location, and display only the Info Window for that searched location automatically. Although we successfully created custom markers, there were still issues displaying the Info Windows because work is still being done to connect the database and the location search bar. As of now, research was done to display the most accessible locations out of some of the most popular places to visit in Detroit (restaurants, attractions, concert venues, etc.), and this research was used to display ten locations on the map without using what a user will search. 

## Research Resources Used

(1) The challenges of living in Detroit while disabled (https://detroit.curbed.com/2019/8/26/20833166/detroit-disability-accessible-housing) 
(2) 2019 Accessibility Guidelines| Network Detroit (https://detroitdh.org/network-detroit-2019/accessibility-guidelines/)

Because we go to school in Detroit, we thought that the first example of custom markers should go in the Detroit area - our browser would zoom in on our local area using our geolocation function (Google Maps Geolocation - Maps API) and display the areas. 

The 2019 Accessibility Guidelines were used to match features (at locations near us) listed at Network Detroit's conference as features that would be used to create "a safe, respectful, and collegial conference environment for the benefit of everyone who attends and for the advancement of research and scholarship in fields supported by the digital humanities." These features were matched with popular destinations in Detroit to see which locations were making an effort to be disabled-friendly, and we then drew the coordinates for the top ten locations. Normally, these locations would be drawn from our database where this research has been done for regions automatically, but because we did not have the capability to accomplish this in the project timeframe, we did it manually to show exactly what we would want the final application to do. 

(3) Info Windows https://developers.google.com/maps/documentation/javascript/infowindows

Code for creating Info Windows was added to our application, however, I ran into several issues where once this code was added, all of our base markers on the map would disappear. Another issue related to the Info Window was that the database could not be connected to display images from the database for star ratings, and there was no way that I could find that would allow us to display only one Info Window at a time. Nothing could be run and tested without deleting the entire base marker on the top accessible locations in the area we were testing, which were supposed to hold the coordinate that we coded. Without the base marker, we could not show the user that there were locations around them that included accessibility features, and we could not display Info Windows for just one location.

## Future Goals

(1) Allow the user search to query information from the database and display only that search's information

As mentioned earlier, we cannot display one specific point from the database and cannot connect Google Maps API tools to our database either. We hope to use the user's input to display only the information they need and keep the base markers displayed even when one Info Window is selected and open. 

(2) Display base markers in three different colors to show levels of accessibility, and develop our database location data around the tiers of accessibility based on general accessibility requirements. 

At the moment, our base markers do not stay on the map if we try to add Info Windows, and research has been done manually. We would like to populate our database with the most accessible locations automatically and then divide the tiers with different colors so that the user can view the tiered locations without opening any other Info Windows. Our goal was to make Able as minimalistic and organized as possible, and this would help us accomplish that goal while keeping the main page from getting cluttered.