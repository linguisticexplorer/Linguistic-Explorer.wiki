## Which question does the *Regular* search answer to?

What language property-values are in the interested group?

### I see, but what does it mean the *property-values*?
That's an hard question... but let me try to explain:
* every language has several properties
* for each property you have a specific value set (or not set)
The regular search let you search - like a filter - the dataset in the group driven by Language / Property / Property-Value Constraints.
You can also decide to hide some fields and scope your search to specific ones: like *Show me only property with values*.

To do this use the **Fields filter** on the **Display** box on top of the page:
[[http://s17.postimage.org/9hyu9rp27/Screen_Shot_2013_02_03_at_2_43_17_PM.png]]

You could also filter languages by specific values, selecting some Constraints in all the boxes below.

## Example:
Whichever language has no Subject Verb ( *No* value) word order and Verb Object ( *Yes* value)?

[[http://s3.postimage.org/x7n0z291f/Screen_Shot_2013_02_03_at_11_57_05_AM.png]]

And click *Search*.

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

The resulting languages are: Fijian and French.

But, in general, you might want to ask something like:
### Can I search for any Property values in the dataset?

Of course you can search this.
Go to the Search Page, select the *Subject Verb* and *Verb Object* as Constraint Properties for the search.

[[http://s4.postimage.org/h7r54owrh/Screen_Shot_2013_02_03_at_11_47_30_AM.png]]  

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
        <th>Language</th>
        <th>Property</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>Faroese</td>
        <td>Subject Verb</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Faroese</td>
        <td>Verb Object</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Fijian</td>
        <td>Subject Verb</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Fijian</td>
        <td>Verb Object</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>French</td>
        <td>Subject Verb</td>
        <td>No</td>
    </tr>
    <tr>
        <td>French</td>
        <td>Verb Object</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Finnish</td>
        <td>Subject Verb</td>
        <td>Yes</td>
    </tr>
</table>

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
        <th>Language</th>
        <th>Property</th>
        <th>Value</th>
    </tr>
    <tr>
        <td>Fijian</td>
        <td>Subject Verb</td>
        <td>No</td>
    </tr>
    <tr>
        <td>Fijian</td>
        <td>Verb Object</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>French</td>
        <td>Subject Verb</td>
        <td>No</td>
    </tr>
    <tr>
        <td>French</td>
        <td>Verb Object</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td>Finnish</td>
        <td>Subject Verb</td>
        <td>Yes</td>
    </tr>
</table>

## Assumptions
If you don't select any Property / Language / Property-Value the action performed by the search engine is to search without any constraint.
Each Constraint box is independent from the next one: selecting only *Property* constraints, the engine will perform the search through all values for those *Properties* in all available Languages in the dataset.
## Limits
There are limits on the size of searchable entries: in case your search will overpass the number of allowed by the search engine - usually on very huge datasets/groups - you will be redirected again to the Search Page with a notification on top page asking to add some constraint to the search.
