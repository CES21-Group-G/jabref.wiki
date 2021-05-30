# Project Maintainability Status

JabRef is a mature software product, as it was first released in 2003 and been receiving continuous support ever since. In this wiki page, the group is evaluating the maintainability status of this project according to 3 criteria: source-code, documentation, and community support. The evaluation follows a 1-5 scale, 1 begin the worst, and 5 being the best.

## Source-code

Picking up such a mature and complex software project raised some concerns within the team in the initial stages since the learning curve was believed to be steep, and the navigation within the source code could be a concern as well. One example would be connecting the events on the GUI to the logic. However, these concerns were quickly suppressed. 

The source code is very modular, clean and perfectly documented, which helped immensely its readability. In general, only the classes are documented, but their responsibilities are very well restricted (following the Single Responsibility Principle), and the suggestive names of the functions dismiss the need for further comments. The project uses Java 15, the use of 'Optionals' is widespread, and these are two features that provide a compact syntax, remove boiler code, and improve a lot the readability of code. The navigation concerns were dealt b using the IntelliJ IDE.

Finally, there is an extensive test suite that covers a lot the source code, and the maintainers demand the addition of test cases to every contributor who wants do pull request their changes and fixes.

**Rate:** 5

## Documentation

As stated before, the documentation within the codebase is efficient and easy to understand. In addition, JabRef has two extensive online documentation pages, one for regular users and one dedicated for [developers](https://devdocs.jabref.org). For the team, The latter was very useful in the initial stages of the project, particularly in setting up the workspace for development. It was not as straightforward as just pushing the 'run' button in the IntelliJ IDE, and this page provides a step-by-step guide to setting it up correctly, and even with support of an Youtube video. 

Finally, this development page also provides guidance and code standards to newcomers, gives an high-level overview of the architecture of the software project, and provides a development strategy.

**Rate:** 5



