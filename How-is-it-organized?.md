# How Terraling is organized or... what is a group?!

Terraling is organized by **Groups**: each group contains an entire set of data.  
Groups are independent each other, so messing up a group won't affect other groups.

If you want to analyze your syntactic data create a **Group**, define how to structure it - with one or two language layers - and fill it with your data.

A **Group** is composed by:
* *Ling* - this represents a Language in the group.
* *Category* - this defines a Property Category and let you subset Syntax Properties.
* *Property* - this defines a Syntax Property.
* *Ling Property* - this Entity is used to store a value for a Language Property.
* *Example* - this defines a Language Property Example.
* *Example Ling Property* - this Entity is used to map the relationship between a Ling, Property and an Example
* *Stored Value* - all text examples
* *Membership* - this represent the role of a user in the group
* *Search* (with *Search Result* ) - this Entity represents a Search action and the following results

## Statistics
Each group has an **Info** page where you can find all the numbers relative to the **Group**, the default route is:
```
localhost:3000/groups/{group_id}
```
In the same page the user will find also an interactive explorer of Languages/Properties Completeness.
[[http://s4.postimage.org/3ro6jrw25/Screen_Shot_2013_02_09_at_8_30_50_PM.png]]

Statistics are also available for specific Languages/Properties: go to the respective Languages or Properties page to find them.

#### Languages page  
[[http://s4.postimage.org/byg6bcm4t/Screen_Shot_2013_02_09_at_8_31_11_PM.png]]

#### Properties page  
[[http://s4.postimage.org/wwmc9flzh/Screen_Shot_2013_02_09_at_8_31_23_PM.png]]