# Welcome to the TsoiChunYin_AddressBook wiki!
## Section A: Description
### 1) State of system:
*   All Features successfully implemented. 
*   Menu display and prompt user to enter appropriate input. 
*   AddressBook.java's methods: find(),remove(),List(),readFromFile() all work according to specifications and passed all unit tests.
*   AddressEntry.java's method: all getter and setter method passed all unit tests.
*   Menu.java's method: all prompt display properly, accept correct value and return correct value, and passed all unit tests.

***

### 2) List of classes:
### 1. Menu Class
* This class doesn't not contain any data structure, rather simple methods to prompt user to enter input and return value.
* For each method: O(n) = 1
### 2. AddressEntry Class
* This class doesn't contain any data structure. This class contain 8 variables where each of them represent an attribute of contact.
* This class contain getter and setter method for each attribute.
** The Big O for each getter and setter method is O(1).
### 3. AddressBook Class
* This class contain a data structure: TreeMap<String, TreeSet < AddressEntry >> to store multiple data Entries.
* This class contains a counter variable to keep track of the number of AddressEntry stored.
* To retrieve/access/edit data inside the data structure, various methods such as add(), find() etc. is introduced.
* Details for each methods:
* * **list()**
>     Print out all AddressEntry inside the TreeMap in alphabetical order
>     Also print the total number of contacts stored inside the TreeMap
>     Big O is O(n*m)
* * **add()**
>     Add AddressEntry into the TreeMap using get() to check for last name existance
>     Does not allow duplicate because of TreeSet
>     Big O is O(log n)
* * **remove()**
>     Method accept any string input as searchInput
>     Get the TreeSet inside the TreeMap base on the searchInput
>     Since application features non-complete input search, we have to loop through all entries' key and compare to the searchInput
>     
>     
>     Big O is O(log n)





