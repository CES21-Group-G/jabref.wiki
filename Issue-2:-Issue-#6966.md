# [Issue #6966](https://github.com/JabRef/jabref/issues/6966): Bulk Copy/Open files

This issue is related to the user experience of the JabRef. The bibliographic references may have files attached to them (usually pdf files), and the user may want to open them. To do that, a right click on one entry shows a list of the possible actions, and one of them is to open the attached file.

In addition, the user may select several entries. Again once right-clicked, a list of possible actions is shown to the user, but the "open file" action is disabled. If the user wants to open all the pdfs of the selected entries, it would have to be done one-ny-ome.

This issue focus on enabling the "open file" action for a bulk of files, those which are selected.

## Requirements

Firstly, the team should reproduce the bug by creating some entries and testing that indeed the open file option is disabled when multiple entries are selected. Then make the necessary fixes on the source code so that the designed use case starts working.


## Source Code files

* [StandardActions.java](https://github.com/CES21-Group-G/jabref/blob/main/src/main/java/org/jabref/gui/actions/StandardActions.java): the class responsible for having a list of possible Actions to be executed
* [RightClickMenu.java](https://github.com/CES21-Group-G/jabref/blob/main/src/main/java/org/jabref/gui/maintable/RightClickMenu.java): the class that responsible for having logic of opening a context menu when the user click on the right button of the mouse
* [OpenMultipleExternalFilesAction](jabref\src\main\java\org\jabref\gui\maintable\OpenMultipleExternalFilesAction.java) : the new class created to implement the logic of opening multiple files at the same time

## Design of the Fix
Given some time to think about it the team agreed to create a new class instead of changing the current one (OpenExternalFileAction.java) so that the logic of opening a single file doesn't get lost and so that the class to open multiple files ( the new one to be implemented ) could have later some more advanced logic to deal with multiple files and optimize the process if needed. After creating the new class and add the option to be called using the right button of the mouse the issue was fixed.

## Solution

First we started by analysing the code used in the class where the problem was occuring, the OpenExternalFileAction, in that class we concluded that it was implemented some logic to deal only with one file selected so we though that the best way to deal with this issue was to add a new option to open multiple files instead of changing the class already existent. We then created the class named OpenMultipleExternalFilesAction (in Figure 1). The new class would have some logic to first define a max number of files to be opened ( the constant "maxNumberOfFiles" ) so that if the developers want to change the values later they can, after that we created some logic to iterate over the objects that were selected and to apply the same logic to open the files as the single file opening class does.

![Newclass.java](https://github.com/tiago-maia/PicturesForCES/blob/main/newclass.PNG)

After having a new logic ready to be used we had to change the class that creates the options that are displayed when the user clicks on the right button of the mouse. That class is the RightClickMenu.java (Figure 2). After some brief inspection we concluded that we needed to create a new action in the class StandardActions.java (Figure 3) to be used in the RightClickMenu class. So we created a new action and used in the RightclickMenu class to call our new OpenMultipleExternalFilesAction class.

![RightClickMenu.java](https://github.com/tiago-maia/PicturesForCES/blob/main/openMultiple.PNG)

![StandardActions.java](https://github.com/tiago-maia/PicturesForCES/blob/main/standardAction.PNG)

Finished the implementation we compiled and runned the aplication to test our new feature and conclude that is indeed working.

