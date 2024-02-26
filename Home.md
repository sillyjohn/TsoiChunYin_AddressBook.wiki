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
>     Get the TreeSet inside the TreeMap base on the searchInput.
>     Since application features non-complete input search, we have to loop through all entries' key and compare to the searchInput.
>     To do so, use .startsWith.
>.    Print all items inside the key's value
>     When found matched, prompt to ask user to delete one of the contacts found.
>     The search time for the related contact, Big O is O(n*m)
>     The remove operation, Big(O) is O(log n)
>     Total Big O is O(n*m + log n)
* * **find()**
>     Method accept any string input as searchInput
>     Get the TreeSet inside the TreeMap base on the searchInput.
>     Since application features non-complete input search, we have to loop through all entries' key and compare to the searchInput.
>     To do so, use .startsWith.
>.    Print all items inside the key's value
>     Big O is O(n*m)
* * **readFromFile()**
>     Method accept any string input as file name
>     Read all data inside the file, Big O is O(m)
>     Then parse all strings inside the file into different variables which passed to create a AddressEntry Object
>     Put the object into the treeMap using add() method, Big O is O(log n)
>     Big O is O(m+ log n)
* * **getNumberOfContact()**
>     Method return a Integer variable of the number of entries inside the addressbook
>     Big O is O(1)

***
## Section B: JavaDoc URL

***
## Section C: UML/Design

***
## Section D: Working Screenshots 

**1) Work Instance A:** \
<img width="741" alt="Screenshot 2024-02-25 at 5 48 34 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/6c2c84db-21a0-4b6b-8df9-eb0f7553595b"> \
<img width="480" alt="Screenshot 2024-02-25 at 5 49 19 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/11ab8d9c-e0cc-468a-bf8f-bbc1497172ab">\
<img width="506" alt="Screenshot 2024-02-25 at 5 49 36 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/2a5010ab-1b2d-4b64-ad41-f29620733567">\
_**Input file:**_\
<img width="704" alt="Screenshot 2024-02-25 at 5 54 31 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/56959807-423f-4c44-a07b-313921862a97">\
**2) Working Instance B**\
***
## Section E: Commit History
<img width="1117" alt="Screenshot 2024-02-25 at 5 34 47 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/b3c0cf5d-4c56-4663-9048-97b37cd912b6">\
<img width="1112" alt="Screenshot 2024-02-25 at 5 33 00 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/afe23104-bfd8-4001-a4c3-d9a60711255d">\
<img width="228" alt="Screenshot 2024-02-25 at 5 25 29 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/0fbcc282-13c0-46b5-a01c-15bcb40eeeb6">\


***
## Section F: Demonstrate Project

***








