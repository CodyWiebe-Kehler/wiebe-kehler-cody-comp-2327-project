# Intermediate Software Development Automated Teller Project

This project will be developed over the course of several assignments.  Each assignment will build on the work done in the previous assignment(s). Ultimately, an entire system will be created to manage bank transactions for clients who have one or more bank accounts.

## Author

Cody Wiebe-Kehler

## Assignment 2

## Assignment 3
This addition of the assignment added the fee and events packages. 

The fee package contains the FeeStrategy interface and its concrete subclasses 
which are implemented on the modified transaction classes to calculate transaction fees. 

The events package implements the Observer pattern via the Event class, the EventListener
interface, and its concrete class LoggingListener. This package allowed for the
transaction class to be modified to notify its listeners when a transaction is
processed.

## Assignment 4
This addition of the assignment added the ui package

This package includes the addition of a new UI application for our program. This
application can be used to search a database of clients (from a static array 
definition for the sake of our assignment), view thier linked account information,
and make deposits/withdrawls to the accounts.

Code wise, this package introduces and makes use of the PySide6 external library
for creating and managing all GUI elements. That includes rthe ClientServicesWindow
class to represent the main window for searching clients, and the ClientTransactionDialog,
for completing a transaction on that account (withdraw/deposit).

## Assignment 5
This assignment included the addition of an executable .exe file to run the UI application developed for the last assignment. This exe was created using the third party python package PyInstaller to generate an .exe file out of the main.py file from assignment 4 and its dependencies.

Additionally, it included the creation of an installer.exe to install the neccessary packages and dependencies to run the program in any windows environment. This .exe was generated using the windows program "Inno Setup Compiler".

Lastly, HTML for a developer focused documentation webpage was generated for the entire project source code. This HTML was generated using the third party python package sphinx and the Read The Docs sphinx theme. This documentation was generated using the docstrings and typehinting done throughout the project.
