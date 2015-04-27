**Product Name:** Jiller

**Team Members:** Ryan Henness, Lindsey Kramer, and JD Michlanski

**Setup Information**
 1.	Open up a web browser with working internet connection. 
	
## Tests

**Test Case Number:** E-4-00

**Author:** Ryan Henness

**Name:** "Search for a tweet"

**Purpose:** When successful, the map page displays a tweet at the tweet's origin, relating to the keyword search.

**Precondition:** The computer is turned on and has an active connection to a network. The Google Chrome Browser or Internet Explorer is installed on the computer.

**Steps:**

1. Visit the following link with Google Chrome or Internet Explorer: http://henness17.github.io/Jiller.
2. Press the "Let's Go" button to be redirected to the map page. 
3. Navigate to the search bar at the top left, and search any keyword, and press search. 
NOTE: Jiller only displays tweets with location enabled. It may take a little while to show a tweet. Also, if it fails to show a tweet at all, the server is down due to the request limit.

**Postcondition:** The browser displays website for Jiller. Affirm that the map displays a tweet that is related to the keyword and that it is being displayed in the correct location on the map.


**Test Case Number:** E-4-01

**Author:** Ryan Henness

**Name:** "Refreshing tweets"

**Purpose:** When successful, a new tweet is displayed at six second intervals. If the tweet disappears and another does not show up, that means the new tweet had a null location, Jiller will search for another tweet again in six seconds.

**Precondition:** The computer is turned on and has an active connection to a network. The Google Chrome Browser or Internet Explorer is installed on the computer.

**Steps:**

1. Visit the following link with Google Chrome or Internet Explorer: http://henness17.github.io/JLRdata.
2. Press the "Let's Go" button to be redirected to the map page. 
3. Navigate to the search bar at the top left, and search any keyword, and press search. 
4. Wait six seconds after the original tweet has popped up, the tweet should then disappear. The map will either be blank or show the next tweet.
NOTE: Again, Jiller only shows tweets with location enabled. So, it may take a while to display a tweet. If it does not display a tweet at all, the server is down due to the request limit.

**Postcondition:** Affirm that the map page is searching for new tweets every six seconds, either finding one or showing a blank map indicating it is searching for a valid addressed tweet.