# [Issue #6966](https://github.com/JabRef/jabref/issues/6966): Bulk Copy/Open files

This issue is related to the user experience of the JabRef. The bibliographic references may have files attached to them (usually pdf files), and the user may want to open them. To do that, a right click on one entry shows a list of the possible actions, and one of them is to open the attached file.

In addition, the user may select several entries. Again once right-clicked, a list of possible actions is shown to the user, but the "open file" action is disabled. If the user wants to open all the pdfs of the selected entries, it would have to be done one-ny-one.

This issue focus on enabling the "open file" action for a bulk of files, those which are selected. The following images demonstrate the issue.

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix02/fix02-01.png" width="70%">

**Figure 1**. "Open file" open is enabled.

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix02/fix02-02.png" width="70%">

**Figure 2**. "Open file" open is disabled when multiple entries are selected.

## Requirements

Firstly, the team should reproduce the bug by creating some entries and testing that indeed the open file option is disabled when multiple entries are selected. Then make the necessary fixes on the source code so that the designed use case starts working. The following UM L diagram displays the proposed use case, where the user should be able to open multiple files when more than one entry are selected.

<img src="https://github.com/CES21-Group-G/resources/blob/master/uml-issue-2.png" width="50%">

**Figure 3**. Use case diagram for the right click menu of selected entries.

## Source Code files

* [StandardActions.java](https://github.com/CES21-Group-G/jabref/blob/main/src/main/java/org/jabref/gui/actions/StandardActions.java): the class responsible for having a list of possible Actions to be executed
* [RightClickMenu.java](https://github.com/CES21-Group-G/jabref/blob/main/src/main/java/org/jabref/gui/maintable/RightClickMenu.java): the class that responsible for having logic of opening a context menu when the user click on the right button of the mouse
* [OpenMultipleExternalFilesAction](jabref\src\main\java\org\jabref\gui\maintable\OpenMultipleExternalFilesAction.java) : the new class created to implement the logic of opening multiple files at the same time

## Design of the Fix
Given some time to think about it, the team agreed to create a new class instead of changing the current one (OpenExternalFileAction.java) so that the logic of opening a single file doesn't get lost and so that the class to open multiple files ( the new one to be implemented ) could have later some more advanced logic to deal with multiple files and optimize the process if needed. After creating the new class and adding it as an option on the right click menu, the issue was fixed.

## Solution

First we started by analysing the code used in the class where the problem was occurring, the OpenExternalFileAction. In that class we concluded that it was implemented some logic to deal only with one file selected so we though that the best way to deal with this issue was to add a new option to open multiple files instead of changing the already existing class. We then created the class named OpenMultipleExternalFilesAction (in Figure 4). The new class would have some logic to first define a max number of files to be opened ( the constant "maxNumberOfFiles" ) so that if the developers want to change the values later they can. After that we created some logic to iterate over the objects that were selected and to apply the same logic to open the files as the single file opening class does. 

In addition, the original OpenExternalFileAction only opens one file of one entry. However, entries can have multiple files and our new class opens all the files of each entry instead of just the first.

![Newclass.java](https://github.com/tiago-maia/PicturesForCES/blob/main/Capture.PNG)

**Figure 4**. Source code of the _OpenExternalFileAction_ class

After having a new logic ready to be used, we had to change the class that creates the options that are displayed when the user clicks on the right button of the mouse. That class is the RightClickMenu.java (Figure 5). After some brief inspection we concluded that we needed to create a new action in the class StandardActions.java (Figure 6) to be used in the RightClickMenu class. So we created a new action and used in the RightclickMenu class to call our new OpenMultipleExternalFilesAction class.

![RightClickMenu.java](https://github.com/tiago-maia/PicturesForCES/blob/main/openMultiple.PNG)

**Figure 5**. Source code of the _RightClickMenu_ class

![StandardActions.java](https://github.com/tiago-maia/PicturesForCES/blob/main/standardAction.PNG)

**Figure 6**. Source code of the _StandardActions_ class

Once the implementation was finished, we compiled and ran the application to test our new feature and conclude that is indeed working. The following images demonstrate the manual testing done on the new feature.

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix02/fix02-03.png" width="70%">

**Figure 7**. "Open multiple files" option menu that, once clicked, opens all the files of the selected entries.

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix02/fix02-04.png" width="70%">

**Figure 8**. Prompt error message that is displayed when the combined total of files exceeds the maximum allowed, 20. In this case, 
that selected entry had more than 20 files associated.

Finally, a pull request was created: [Fix #6966](https://github.com/JabRef/jabref/pull/7732), and waiting for feedback from the authors