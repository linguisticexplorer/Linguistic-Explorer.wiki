## Which question does the *Implication Both* search answer to?

The modifier Both means that the search is performed only to those property-values set as Constraints on *both* sides - so both *antecedent* and *consequent*.

### I see, but what does it mean the *Implication* search?
We have a dedicated page for this: [[Implication]]!

## Explanation:

If you want to search for some relationship of a property-value with another property-value the *Implication Both* search might be the right search to do, and it let you select which constraint you want to have in the search, as Properties and/or Languages.

## Example:
Whichever language has no Subject Verb ( *No* value) word order also has Verb Object ( *Yes* value)?

[[http://s3.postimage.org/x7n0z291f/Screen_Shot_2013_02_03_at_11_57_05_AM.png]]

Select the *Implication Both* in the **Advanced Panel**
[[http://s4.postimage.org/yz2rj5c65/Screen_Shot_2013_02_03_at_11_47_50_AM.png]]  

CONSTRAINTS:
* *Subject Verb* Property, only *No* values.
* *Verb Object* Property, only *Yes* values.

Think to a dataset like the following:
<table>
    <tr>
        <th>Property Name</th>
        <th>Faroese</th>
        <th>Fijian</th>
        <th>French</th>
        <th>Finnish</th>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Adjective Degree</td>
        <td>No</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Verb Object</td>
        <td>No</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
</table>

In the dataset above two languages has the combination
```
Subject Verb:No ==> Verb Object:Yes
```
The resulting languages are: Fijian and French.

But, in general, you might want to ask something like:
### Can I see all possible implications of these Properties in the dataset?

Of course the *Both Implication* search can do this.
Go to the Search Page, select the *Subject Verb* and *Verb Object* as Constraint Properties for the search.

[[http://s4.postimage.org/h7r54owrh/Screen_Shot_2013_02_03_at_11_47_30_AM.png]]  

Select the *Implication Both* in the **Advanced Panel**
[[http://s4.postimage.org/yz2rj5c65/Screen_Shot_2013_02_03_at_11_47_50_AM.png]]  

CONSTRAINTS:
* *Subject Verb* Property, all values.
* *Verb Object* Property, all values.

and for the following dataset:
<table>
    <tr>
        <th>Property Name</th>
        <th>Faroese</th>
        <th>Fijian</th>
        <th>French</th>
        <th>Finnish</th>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>Yes</td>
        <td>No</td>
        <td>No</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Adjective Degree</td>
        <td>No</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
    <tr>
        <td>Verb Object</td>
        <td>No</td>
        <td>Yes</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
</table>

The result it's this:
<table>
    <tr>
        <th>Property Antecedent : Value</th>
        <th>Property Consequent : Value</th>
        <th>Number of Languages</th>
        <th>Languages</th>
    </tr>
    <tr>
        <td>Subject Verb : No</td>
        <td>Verb Object : Yes</td>
        <td>2</td>
        <td>French, Fijian</td>
    </tr>
    <tr>
        <td>Verb Object : Yes</td>
        <td>Subject Verb : No</td>
        <td>2</td>
        <td>French, Fijian</td>
    </tr>
    <tr>
        <td>Verb Object : No</td>
        <td>Subject Verb : Yes</td>
        <td>1</td>
        <td>Faroese</td>
    </tr>
</table>

So, the *Adjective Degree* property is completely ignored, performing the *Both* search with two others properties as Constraints.

### But what if I want to set also Languages as Contraints?
Of course you can!
Now we add to the Contraints select above the Languages **Fijian**, **French** and **Finnish**.
[[http://s9.postimage.org/aa6yvzmrz/Screen_Shot_2013_02_03_at_12_07_26_PM.png]]

CONSTRAINTS:
* *Subject Verb* Property, all values.
* *Verb Object* Property, all values.
* Only Languages: *Fijian*, *French*, *Finnish*.

The result will be the following:
<table>
    <tr>
        <th>Property Antecedent : Value</th>
        <th>Property Consequent : Value</th>
        <th>Number of Languages</th>
        <th>Languages</th>
    </tr>
    <tr>
        <td>Subject Verb : No</td>
        <td>Verb Object : Yes</td>
        <td>2</td>
        <td>French, Fijian</td>
    </tr>
    <tr>
        <td>Verb Object : Yes</td>
        <td>Subject Verb : No</td>
        <td>2</td>
        <td>French, Fijian</td>
    </tr>
</table>

## Assumption and Limits
### Assumptions
If you don't select any Property / Language / Property-Value the action performed by the search engine is to search without any constraint.
Each Constraint box is independent from the next one: selecting only *Property* constraints, the engine will perform the search through all values for those *Properties* in all available Languages in the dataset.
### Limits
There are limits on the size of searchable entries: in case your search will overpass the number of allowed by the search engine - usually on very huge datasets/groups - you will be redirected again to the Search Page with a notification on top page asking to add some constraint to the search.
