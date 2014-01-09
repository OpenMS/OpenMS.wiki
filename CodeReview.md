
== Code Review Process ==


Non-trivial commits require a code review by other OpenMS developers.
The developer who commited the code should create the ticket and assign two other developers as reviewers.
Ideally they should know the affected part of the library.


Create the ticket:
 * create a review ticket and name reviewer (since Trac cannot handle multiple owners for a ticket you need to add the reviewers as CC or email them directly)
 * state the SVN Revision, e.g. [1234]
 * optionally state any dependent tickets or small TODO's which are to be closed/done once the review is accepted

Review the ticket:
 * check for clean interface (also INI-Parameter names and description) and documentation
 * check code efficiency and potential sources of error (will it crash on unusual input?)
 * check coding convention compliance
 * check if tests are passing (see CDash)
 * for visualisation: test it out on your platform (there is no nightly test for visuals)
 * for enthusiasts: apply your own data


more details and example process will follow soon
