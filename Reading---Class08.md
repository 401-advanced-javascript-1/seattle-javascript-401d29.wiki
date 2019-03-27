SQL vs NoSQL:

Although both are databases at their core, there are many differences in the application of NoSQL and SQL databases.  Below I will highlight pros and cons of each type, and where one may be preferred to the other based on application.

NoSQL:
- These are distributed databases which are document based and do not have standard schema to adhere to. 
- They are horizontally scalable and load can be increased by increasing servers
- They are typically not for complex query types because there are no standard interfaces to perform querying.
- By nature, NoSQL databases are good for hierarchical data due to data being stored in key-value pairs.
- Databases are not a good fit for transactional based applications due to unstable nature.
- Typically support is community based and harder to come by and deployment susceptible to having issues

SQL:
- These are relational, table based databases
- They have a predefined schema, so it is harder to accommodate dynamic use cases
- Are a better option for complex query types due to query standardization
- They are vertically scalable and load increases require more processing power
- Are good for transactional applications due to the stable nature which preserves atomicity and data integrity
- Typically have solid support from vendors which enables more straightforward deployment