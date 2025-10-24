# Airbnb Market Analysis

The goal of this project is to analyze, understand, visualize, and communicate the Airbnb demand / supply in the market. 

### Project Description
-----------------------

A new city manager for Airbnb has started in Dublin and wants to better understand:

*   what guests are searching for in Dublin,
    
*   which inquiries hosts tend to accept.
    

Based on the findings the new city manager will try to boost the number and quality of hosts in Dublin to fit the demands from guests. The goal of this challenge is to analyze, understand, visualize, and communicate the demand / supply in the market. 

The analysis will help answer the following questions:

*   what the gaps are between guest demand and host supply that the new city manager could plug to increase the number of bookings in Dublin,
    
*   what other data would be useful to have to deepen the analysis and understanding.
    

### Data Description
--------------------

There are 2 datasets

1.  **searches.tsv** - Contains a row for each set of searches that a user does for Dublin
    
2.  **contacts.tsv** - Contains a row for every time that an assigned visitor makes an inquiry for a stay in a listing in Dublin
    

**searches** dataset contains the following columns:

*   **ds** - Date of the search
    
*   **id\_user** - Alphanumeric user\_id
    
*   **ds\_checkin** - Date stamp of the check-in date of the search
    
*   **ds\_checkout** - Date stamp of the check-out date of the search
    
*   **n\_searches** - Number of searches in the search set
    
*   **n\_nights** - The number of nights the search was for
    
*   **n\_guests\_min** - The minimum number of guests selected in a search set
    
*   **n\_guests\_max** - The maximum number of guests selected in a search set
    
*   **origin\_country** - The country the search was from
    
*   **filter\_price\_min** - The value of the lower bound of the price filter, if the user used it
    
*   **filter\_price\_max** - The value of the upper bound of the price filter, if the user used it
    
*   **filter\_room\_types** - The room types that the user filtered by, if the user used the room\_types filter
    
*   **filter\_neighborhoods** - The neighborhoods types that the user filtered by, if the user used the neighborhoods filter
    

**contacts** dataset contains the following columns:

*   **id\_guest** - Alphanumeric user\_id of the guest making the inquiry
    
*   **id\_host** - Alphanumeric user\_id of the host of the listing to which the inquiry is made
    
*   **id\_listing** - Alphanumeric identifier for the listing to which the inquiry is made
    
*   **ts\_contact\_at** - UTC timestamp of the moment the inquiry is made.
    
*   **ts\_reply\_at** - UTC timestamp of the moment the host replies to the inquiry, if so
    
*   **ts\_accepted\_at** - UTC timestamp of the moment the host accepts the inquiry, if so
    
*   **ts\_booking\_at** - UTC timestamp of the moment the booking is made, if so
    
*   **ds\_checkin** - Date stamp of the check-in date of the inquiry
    
*   **ds\_checkout** - Date stamp of the check-out date of the inquiry
    
*   **n\_guests** - The number of guests the inquiry is for
    
*   **n\_messages** - The total number of messages that were sent around this inquiry
