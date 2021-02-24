# This is Wiki for ICP6!


***

## Objective:

1. Create an application in Angular which displays nearby restaurants (Hint: Use Foursquare API)

2. Create an application in Angular which displays recipes (Hint: Use EDAMAM API)

   If possible, combine both the APIs in a single application.


## Tools and technologies used:

* HTML
* CSS
* Angular
* Typescript
* Webstorm
* Jquery
* Edamam API
* Foursquare API


## Approach:


There are 4 other components in this project mainly,

### 1. Header Component

This is a navbar component where we attach all our component links for easy routing

_The HTML file for the Header component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/1a.png)


_The Typescript file for the header component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/1b.png)


### 2. Home Component

This is a component where we introduce our newsletter and ask users to submit their email address

_The HTML file for the Home component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/2a.png)


_The Typescript file for the Home component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/2b.png)



### 3. Search Recipe Component

This is a component where we include our APIs and get the details from the Edamam and Foursquare websites.


_The HTML file for the Search Recipe component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/3a.png)


_The Typescript file for the Search Recipe component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/3b.png)



### 4. Contact Us Component

Here the contact Info is displayed,

_The HTML file for the Contact us component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/4a.png)


_The Typescript file for the Contact us component is_

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/4b.png)


And the app component HTML File 

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/5a.png)

And the **app routing component** is where we write all the routing components which are redirected by
`<router-outlet> </router-outlet>` in app component.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/5b.png)


We register for Edamam API credentials from the developer access, where we get the details about the food recipe preparation.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/6a.png)


We register for Foursquare API credentials from the developer access, where we get the nearby locations.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/6b.png)


## Output:

This is the Home Page:

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/7a.png)


This is the Contact Us Page:

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/7b.png)


This is the Search Recipe Page where only the recipe is entered and we get the results of recipe preparations.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/7c.png)


This is the Search Recipe Page where both the recipe and location are entered and we get the results from both the APIs (Edamam, Foursquare) and the result is displayed.

![](https://github.com/avinashganguri/WebMobile-UMKC/blob/main/Web/ICP6/Documentation/7d.png)


***




