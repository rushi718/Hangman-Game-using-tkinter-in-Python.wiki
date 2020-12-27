# Welcome to the Hangman-Game-using-tkinter-in-Python wiki!
Making a Hangman Game with GUI in Python using Tkinter the following are the pre-requisites you should have knowledge about.
## Pre-requisites:
1. Basic Knowledge of Python and Oops in Python.
2. Basic Knowledge of Tkinter module.

## How Hangman Game Works?
Hangman is a word guessing game. The word to be guessed by the player is randomly selected, the player has some number of lives to guess that word by guessing the character, every incorrect guess will reduce the life by one.

## Insights of code:
* mywords  is a list and it is empty initially
* commonword is a text file contains different words.
* The list mywords stores different words from the text file.
* random.choice method selects a random word from the list mywords.
* '\n' is removed from the word.

* p is of a list type.
* actual is also of a list type.
* Initially,
actual contains elements of the randomly generated word and p contains underscore (‘_’)  character, the number of underscores in p equals to the length of the randomly generated word
* For example, the randomly generated word is apple so initially p= [‘_’ , ‘_’ , ‘_’ , ‘_’ , ‘_’] and
actual= [‘a’, ‘p’, ‘p’, ‘l’, ‘e’]
* Hangman is a Class and master is Tk root widget
* structure() is also a member function of the Hangman class, it defines the structure of GUI. GUI contains Tkinter widgets like Entry, Label, Canvas, Button, Messagebox.
* current_status and reset are also member functions of class Hangman. current_status  function updates the label if the user guesses the correct character. and the reset function used to clear the Entry widget of GUI.
* The Submit is also a member function of class Hangman. It has the functionality to check whether the word guessed by the user is present in the randomly chosen word or not. If the word is present then the Label is updated by calling function current_status else the count is incremented by 1 and accordingly the parts of the Hangman are shown with the help of the Canvas widget.
* The main function part involves, Creation of the Tk root widget. Creation of Object of Class Hangman.