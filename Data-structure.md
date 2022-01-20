Innbyggerpanelet consists of several tables that enable the functionality of the application. 

This diagram shows third and current iteration. 

![Innbyggerpanelet DB drawio (4)](https://user-images.githubusercontent.com/43012250/149298023-f905769d-aeac-4df3-b195-be10578c4408.png)

**Criteria**: This table will be administrated by the research-ops team and consists of personal user traits that can be used in discovering candidates for insight work within NAV. 
- Example: The user makes use of screen-reader software. 

**Consent**: This table will also be administrated by the research-ops team and is a collection of consents that can be asked of candidates.
- Example: Candidate agrees to recorded during insight work. 

**Candidate**: This table is a many-to-many relation between User and Insight. Is used to define whether or not a user is participating in a specific insight work. Enables relevancy grading to be calculated at the time of creation, and be visible for historic reference. 

**Insight**: Defines insight work. Each work is associated with a project, and provides basic information about the work. The required criteria, consents and candidates are derived from the respective relations. 

**Project**: Serves as a grouping utility for several Insights. Also includes information about which team members are participating, although this is not illustrated in the third iteration of the diagram. 

**User**: Basic user information. Data such as age, experience and employment will be derived from related traits at the user´s discretion. 
