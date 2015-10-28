## Welcome to the AddressBook wiki!
### Introduction
Address book is a minimal PIM(personal information manager). This software is written in Python. It is currently in development. The [sources](https://github.com/sanchitsamuel/AddressBook) available for you guys to mess around

***

### Usage

    usage: command -option [required_input]
    |---command: 'print': prints the first name of all contacts in the order added
    |   options:
    |     -l   : prints all the fields of all the contacts in the order added
    |     -l []: prints all the contacts with the specified field format in the order added
    |     -o   : prints all the fields of all the contacts in the lexical order
    |     -o []: prints all the contacts with the specified field format in the lexical order
    |     -s []: searches and prints the contact info of the input name
    |---command: 'new': creates a new contact entry
    |---command: 'edit []': edits the given contact
    |---command: 'delete []': deletes the given contact
    |---command: 'field': lists all the fields with their core names to their visible names
    |   options:
    |     -n   : adds new field to the database
    |---command: 'refresh': refreshes the cache, you don't really need to use this, but if the app displays
    |            old or deleted data then this might help
    |---command: 'about': displays information about the software, version authors and other stuff'''