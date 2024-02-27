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
[https://sillyjohn.github.io/TsoiChunYin_AddressBook/](https://sillyjohn.github.io/TsoiChunYin_AddressBook/)
***
## Section C: UML/Design
![UMLV2 drawio](https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/dc920d92-a55b-45b7-854c-632619c4f3f5)

***
## Section D: Working Screenshots 

**1) Work Instance 1:** \
<img width="741" alt="Screenshot 2024-02-25 at 5 48 34 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/6c2c84db-21a0-4b6b-8df9-eb0f7553595b"> \
<img width="480" alt="Screenshot 2024-02-25 at 5 49 19 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/11ab8d9c-e0cc-468a-bf8f-bbc1497172ab">\
<img width="506" alt="Screenshot 2024-02-25 at 5 49 36 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/2a5010ab-1b2d-4b64-ad41-f29620733567">\
_**Input file:**_\
<img width="704" alt="Screenshot 2024-02-25 at 5 54 31 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/56959807-423f-4c44-a07b-313921862a97">\
**2) Working Instance 2**\
<img width="769" alt="Screenshot 2024-02-25 at 5 58 30 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/aa123280-ca9c-42a0-8ac6-bd76bf9e99f6">\
<img width="729" alt="Screenshot 2024-02-25 at 6 00 13 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/d0ba7741-e7dc-492e-b909-2a5b50cac8fb">\
<img width="668" alt="Screenshot 2024-02-25
 at 6 00 29 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/90a5c210-7929-4699-b9ec-061e0dd3eb32">\
**2) Working Instance 3**\
<img width="662" alt="Screenshot 2024-02-25 at 6 04 04 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/29d5d820-5b36-4131-934e-2dc8553982d0">\
<img width="599" alt="Screenshot 2024-02-25 at 6 04 53 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/6b90e10a-22c9-4190-9e84-6a97797251b5">\
<img width="525" alt="Screenshot 2024-02-25 at 6 06 07 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/a518909e-e908-4273-83d7-3162e68d6dbf">
<img width="656" alt="Screenshot 2024-02-25 at 6 06 17 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/1d6162ce-a20f-49d6-96b4-5ce98373a4aa">
**2) Working Instance 4**\
<img width="702" alt="Screenshot 2024-02-25 at 6 11 27 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/f1bfd325-b853-4187-b03f-7ced1281a0d0">
<img width="568" alt="Screenshot 2024-02-25 at 6 12 33 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/8dcad64b-c213-4681-89a9-654d9654537f">


***
## Section E: Commit History
<img width="1117" alt="Screenshot 2024-02-25 at 5 34 47 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/b3c0cf5d-4c56-4663-9048-97b37cd912b6">\
<img width="1112" alt="Screenshot 2024-02-25 at 5 33 00 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/afe23104-bfd8-4001-a4c3-d9a60711255d">\
<img width="228" alt="Screenshot 2024-02-25 at 5 25 29 PM" src="https://github.com/sillyjohn/TsoiChunYin_AddressBook/assets/63266697/0fbcc282-13c0-46b5-a01c-15bcb40eeeb6">\



***
## Section F: Demonstrate Project
[https://youtu.be/RxzpgoTuh2Y](https://youtu.be/RxzpgoTuh2Y)
***








