# [Issue #7633](https://github.com/JabRef/jabref/issues/7633): Unable to download arXiv PDFs if Title contains curly brackets

This issue is related to the fetcher of articles from arXiv, a free distribution service and an open-access archive for articles. ArXiv offers a public API access, allowing easy access and interoperability to the article that this service hosts.

JabRef, as a reference management tool, provides a way to easily fetch the articles from many services, and one of them is arXiv. However, it was detected that the class dedicated to fetch articles from this service is unable to find the links whose article title has curly braces. The author of the issue had interoperability problems when using a third-party resource to pull in several BibTex sources at once, because it was automatically putting the braces around capitalised words. However, the third-party resources was not specified. 

The following images demonstrate the issue.

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix01/fix01-02.png" width="70%">

**Figure 1**. Addition of an entry, used to added an entry with curly braces on the title, and one without

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix01/fix01-03.png" width="70%">

**Figure 2**. Get the full text option, used to get the pdf file of that entry.

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix01/fix01-04.png" width="70%">

**Figure 3**. Get the full text option on a valid entry, fetches the pdf

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix01/fix01-06.png" width="70%">

**Figure 4**. Get the full text option on an invalid entry (one with the curly braces), prompts an error message

## Requirements
Firstly, the team should reproduce the bug. Then, building one or more test cases that are able to detect it, and make the necessary fixes on the source code so that the designed test cases pass.

## Source Code files
* [ArXiv](https://github.com/CES21-Group-G/jabref/blob/main/src/main/java/org/jabref/logic/importer/fetcher/ArXiv.java): the class responsible for fetching article from arXiv.
* [ArXivTest](https://github.com/CES21-Group-G/jabref/blob/main/src/test/java/org/jabref/logic/importer/fetcher/ArXivTest.java): the class that has test cases for ArXiv.

## Design of the Fix
In order to be able to automatically reproduce the fix, the first step was to build test cases that fail due to the raised issue. These test cases not only detect the issue, but can also prove that the issue is fixed and can be used in the future for regression testing.

Then, the issue is fixed. According to the description, removing the curly braces before executing the query to the API should suffice.

## Solution
After building the test cases that detect the issue (in Figure 1), the source code of the ArXiv file was explored, particularly the **_findFullText_** method because that is the one that is being tested. This method takes an instance of a BibEntry as argument. This class holds the query parameters that will be used to construct the query that will be sent to the ArXiv API. The query will ultimately be used to retrieve the search results from the API.

![ArXivTest.java](https://github.com/CES21-Group-G/resources/blob/master/filediff-arxivtest.png)

However, this method delegates the BibEntry argument to the **_searchForEntries_**. This method ultimately builds the query, and performs the search on the API. At some point in this method, the parameter for Title of the BibEntry object is checked, and is used on the query if it exists. This is where the issue could be fixed. Since it uses Optionals, an extra map method was added to remove the curly braces. 

For that, the StringUtil class of the project was explored to check if a method which accomplishes the removal of curly braces already exists. Since it was not found (the closest one was a method that removed the curly braces of uppercase letters), an extra method was added to this class. This extra method, **_removeBracesAroundCapitalizedWords_**, tries to find a match for the regex this issue is looking for (capitalised words wrapped in curly braces), and removes the curly braces.

![StringUtil.java](https://github.com/CES21-Group-G/resources/blob/master/filediff-stringutil.png)

After debugging, this method accomplishes the removal of curly braces. However, the test case still failed. This was due to a final check that the **_searchForEntries_** method did just before returning the result. It checks for string similarity between the Title field of the BibEntry and the title of the search result. Therefore, the removal the curly braces was needed again for this check.

![ArXiv.java](https://github.com/CES21-Group-G/resources/blob/master/filediff-arxiv.png).

In addition to the unit tests, some manual testing was also conducted to check if the proposed fix was evident in the application. The following image shows the issue fixed, as once the "get full text" option is clicked, the application fetches the pdf file for an entry that has curly braces on the title.

<img src="https://github.com/CES21-Group-G/resources/blob/master/fix01/fix01-07.png" width="70%">

Finally, a pull request was created. However, another solution had been reached prior to our solution. It removes every curly braces in a title instead of just the ones around capitalised words, which was the cause of the issue. One of the authors commented on our pull request, and did not see any need to create a more complex and specific logic to remove the curly braces.

<!--
* issues. Identify the issue, using the issue system of the project (GitHub, Bitbucket, Track, etc.), study it, and describe it very shortly, compiling the most relevant information you found about it.
* requirements. If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can describe it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.
* source code files. List the names of the files and code fragments, directly and indirectly, involved with the issue.
* design of the fix. Do a straightforward UML diagram that helps in illustrating how you plan to fix the issue. You may use one or all UML diagrams (classes, sequence, states, etc.)
* fix source code. Describe the code you wrote to fix the issue, packaging as a patch-file.
submit the fix. Submit the fix to the project as a pull-request, or a patch, depending on how it is supposed to submit fixes in your project.
-->