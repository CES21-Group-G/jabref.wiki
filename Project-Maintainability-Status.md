# Project Maintainability Status

JabRef is mature software product, as it was first released in 2003 and been receiving continuous support ever since. In this wiki page, the group is evaluating the maintainability status of this project according to 3 criteria: source-code, continuous support, and community support. The evaluation follows a 1-5 scale, 1 begin the worst, and 5 being the best.

## Source-code

Picking up such a mature and complex software project raised some concerns within the team in the initial stages since the learning curve was believed to be steep, and the navigation within the source code could be a concern as well. One example would be connecting the events on the GUI to the logic. However, these concerns were quickly suppressed. 

The source code is very modular, clean and perfectly documented, which helped immensely its readability. In general, only the classes are documented, but their responsibilities are very well restricted (following the Single Responsibility Principle), and the suggestive names of the functions dismiss the need for further comments. The project uses Java 15, the use of 'Optionals' is widespread, and these are two features that provide a compact syntax, remove boiler code, and improve a lot the readability of code. The navigation concerns were dealt by the use of the IntelliJ IDE.

**Rate:** 5

