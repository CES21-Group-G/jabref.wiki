# [Issue #7633](https://github.com/JabRef/jabref/issues/7633): Unable to download arXiv PDFs if Title contains curly brackets #7633

This is issue is related to the fetcher of articles from arXiv, a free distribution service and an open-access archive for articles. ArXiv offers a public API access, allowing easy access and interoperability to the article that this service hosts.

JabRef, as a reference management tool, provides a way to easily fetch the articles from many services, and one of them is arXiv. However, it was detected that the class dedicated to fetch articles from this service is unable to find the links whose article title has curly braces. The author of the issue had interoperability problems when using a third-party resource to pull in several BibTex sources at once, because it was automatically putting the braces around capitalised words. However, the third-party resources was not specified.

## Requirements
Firstly, the team should reproduce the bug. Then, building one or more test cases that are able to detect it, and make the necessary fixes on the source code so that the designed test cases pass.

## Source Code files
* [ArXiv](https://github.com/CES21-Group-G/jabref/blob/main/src/main/java/org/jabref/logic/importer/fetcher/ArXiv.java): the class responsible for fetching article from arXiv.
* [ArXivTest](https://github.com/CES21-Group-G/jabref/blob/main/src/test/java/org/jabref/logic/importer/fetcher/ArXivTest.java): the class that has test cases for ArXiv.

## Design of the Fix
In order to be able to automatically reproduce the fix, the first step was to build test cases that fail due to the raised issue. These test cases not only detect the issue, but can also prove that the issue is fixed and can be used in the future for regression testing

Then, the issue is fixed. According to the description, removing the curly braces before executing the query to the API should suffice.

## Solution



<!--
* issues. Identify the issue, using the issue system of the project (GitHub, Bitbucket, Track, etc.), study it, and describe it very shortly, compiling the most relevant information you found about it.
* requirements. If applicable, describe the application's requirements (web, mobile, desktop) underlying the issue in its context. You can describe it in the form of feature descriptions, user stories, use cases, and if applicable, add screenshots.
* source code files. List the names of the files and code fragments, directly and indirectly, involved with the issue.
* design of the fix. Do a straightforward UML diagram that helps in illustrating how you plan to fix the issue. You may use one or all UML diagrams (classes, sequence, states, etc.)
* fix source code. Describe the code you wrote to fix the issue, packaging as a patch-file.
submit the fix. Submit the fix to the project as a pull-request, or a patch, depending on how it is supposed to submit fixes in your project.
-->