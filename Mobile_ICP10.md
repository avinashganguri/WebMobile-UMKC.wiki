# Welcome to the Mobile ICP 10 Wiki!


***

## Objective: To create an Earthquake App

## Tools and Technologies:

* Android Studio
* Java JDK
* Android SDK
* API: https://earthquake.usgs.gov/fdsnws/event/1/

## Approach

1. _Editing the QueryUtils.java with three TODO's,_

**TODO1:** Create a URL from the requestUrl string and make a GET request to it

**TODO2:** Read from the Url Connection and store it as a string(jsonResponse)

**TODO3:** Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of
                        "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them
                        Add each earthquake object to the list(earthquakes) and return it.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Mobile/ICP10/Documentation/1.png)



2. _Completing the other TODO's in EarthquakeActivity.java file_

**TODO4:** Create a new intent to view the earthquake URI.Send the intent to launch a new activity

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Mobile/ICP10/Documentation/2.png)



3. _The final TODO in Android Manifest File,_

**TODO 5:** Add internet permission

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Mobile/ICP10/Documentation/3.png)



## Output:

The Main Activity file can be seen with different Locations with their earthquake magnitude as a list items with the help of the adapter.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Mobile/ICP10/Documentation/4.png)



When a location(a list item) is pressed, it is redirected to the USGS website of that particular location for more details.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Mobile/ICP10/Documentation/5.png)



***





