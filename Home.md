**Section A**: 


Address Book is a program that saves a user's entries in a list.
The user can add entries by typing in the first and last name, street, city, state, phone number, zip code, and email address of a contact.
In addition to manually entering data, you can use a file to do so.
The user can also delete and search for entries by last name.
The current list of entries can be viewed by the user.
All of these features are accessible through a user driven menu. 


A.1) **State of System**: 
All features of the program (loading from file, addition, removal, find, listing) are working as intended.


A.2) **List of Classes**:
 
Menu: Displays the program menu. O(1)


Loading from file: Reads and loads a file containing an entry (or multiple) into the address book. O(n)


Addition: Adds an entry into the address book. O(1)


Removal: Finds and removes an entry via last name from the address book. O(n)


Find: Finds an entry via last name from the address book. O(n)


Listing: Prints the current list of entries in the address book. O(1)



**Section B**: [JavaDoc for Address Book](https://rramirez77.github.io/Ramirez_AddressBook/)


**Section C**: 

UML Class Hierarchy Diagram: 



**Section D**: 

Working Screenshots: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:


D.1) Work Instance 1: Read in entries from data file followed by listing. The data file must contain a minimum of 5 addresses. Show output screenshot and also show corresponding contents of data file

D.2) Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result of a new listing to standard output

D.3) Work Instance 3: Removal of a entry followed by a listing.

D.4) Work Instance 4: Find using input that should retrieve at least one entry.Then find using input that should retrieve no entries.

**Section E**: Commit History Screen shots showing the GitHub repository commits and Code tree

**Section F**: Demonstrate Project through YouTube video - 


