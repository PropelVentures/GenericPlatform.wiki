## Generic  Web Application Platform
The purpose of this project is to create a simple set of web pages and MySQL tables that (eventually) will allow us to copy and turn-around many different kinds of web applications.
These applications will have in common the following architecture and functionality:
### A “User System”   
- A set of tables defining user profiles, settings etc.
- users can be organized into “types”, and into groups.  (or whatever kind of categorization we choose. 
- A set of pages for user signup, login, account/setting management
### A “Project” System
- Allows users to create one or more “projects” or “products”  that can be offered to other users.  (depending on the specific application, this might be a product for sale, a service or even a project that other users might invest money)
- A set of tables to track the “projects” and to manage the specific behavior of the “projects” (e.g. an expiration date)
- A set of pages that allow users to create these projects, and post them “live” on the system, and pages where other users can explore, search and find the projects
### The “Transaction” system
- Specifically manages how users interact with the “projects”  (e.g. purchases, comments, feedback)
- A record of each transaction is record, and users can see the history of transactions that concern them.
- Transactions can be “opened” and “closed”

### Examples of how the above 3 system components are used in popular platforms.
Note - these are not necessarily examples of how we will use the platform - but just stated here for the purposes of illustration.

### Ebay  (example 1)
- If we wanted to recreate eBay with the above 3 component system we should be able to do it.
- users would register and signup, and enter in profile information.  (users can be of “type” seller or buyer, or both.
- users could edit profile information and adjust account settings.
- users then would create/post “products” - each product has a set of parameters that dictate its display and behavior
- users then “post” the product (make them “live” and available for other users.
- Products have specific pricing, availability (and expirations)
- Other users can search, browse or be alerted to new products
- Users “transact” with products by buying them.
- users can leave comments and feedback for the products
- users can see the history of products they have bought (or sold)

### Kickstarter (example 2)
- If we wanted to recreate the popular “crowdfunding” site with the above 3 component system we should be able to do it.
- users would register and signup, and enter in profile information.  
- Users can be of “type” project-creator, project-donor, or both.
- users then would create/post “projects” - each project has a set of parameters that dictate its display and behavior
- users then “post” the project (make them “live” and available for other users.
- Projects (in this case) are for other users to contribute money  and the projects have a specific funding goal.
- Other users can search, browse or be alerted to new projects
- Users “transact” with projects by ‘pledging’ money to them 
- users can leave comments and feedback for the projects
- users can see the history of projects they have donated money to.

### The Data Table and Underlying Functionality:
- To handle user profiles, logins, user settings and a way to categorize users because some users are like buyers and other users are like sellers but for the system they are all users.
- In the most of the systems certain users are able to create a special kind of “project” (sometimes it is a product for sale). Usually one user can have many of these “projects” and other users can do something with the “project”.
- To the system the projects are just another database.
- In this system some users can create and manage their “projects”.
- Users can browse/search/match/view each other profiles and projects.
- All of this is the the same no matter what the system.
- The only difference is the “Transaction” system.

The transaction makes the system unique.
A transaction in the system is the start and the end of a “project”.
