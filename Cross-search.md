## Which question does the *Cross* search answer to?

Looking at some properties, what combinations of values are found, and what combinations are not?

How often are particular combinations of values found?

The **Cross** function allows a comparison among a pair of properties on all or a subset of languages.

The **Cross** search engine supports **up to 6 properties** for each search.

The essential function of Cross is to form tables that are similar to the tetrachoric tables of [Greenberg 1963] (http://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=2&cad=rja&ved=0CDkQFjAB&url=http%3A%2F%2Fwww.sfs.uni-tuebingen.de%2F~gjaeger%2Flehre%2Fws0910%2FlanguagesOfTheWorld%2Fgreenberg.pdf&ei=-QcUUeH4IqnW0QWkwICwDg&usg=AFQjCNHxilUmkdTk5uVBXmsU0gXScSCYTQ&sig2=9IJOaHs0aGFg2Dzf6JRXLw).

## Example:
We can add some Property Constraints selecting from the Properties box **Subject Verb** and **Verb Object**.
[[http://s4.postimage.org/h7r54owrh/Screen_Shot_2013_02_03_at_11_47_30_AM.png]] 

Select the **Cross** radio button from the *Property* box and click **Search**
[[http://s17.postimage.org/wbk116qan/Screen_Shot_2013_02_03_at_3_20_17_PM.png]]

CONSTRAINTS:
* **Subject Verb** and **Verb Object** Properties.

For the following dataset:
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
        <td>No</td>
        <td>Yes</td>
        <td>-</td>
    </tr>
</table>

The result will be the following:
<table>
    <tr>
        <th>Property Name</th>
        <th>Value</th>
        <th>Property Name</th>
        <th>Value</th>
        <th>Number of Languages</th>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>No</td>
        <td>Verb Object</td>
        <td>Yes</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>Yes</td>
        <td>Verb Object</td>
        <td>No</td>
        <td>1</td>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>No</td>
        <td>Verb Object</td>
        <td>No</td>
        <td>0</td>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>Yes</td>
        <td>Verb Object</td>
        <td>Yes</td>
        <td>0</td>
    </tr>
</table>

### But what if I want to set also Languages as Contraints?
Of course you can!
Now we add to the Constraints selected above the Languages **Fijian**, **French** and **Finnish**.
[[http://s9.postimage.org/aa6yvzmrz/Screen_Shot_2013_02_03_at_12_07_26_PM.png]]

CONSTRAINTS:
* *Subject Verb* and *Verb Object* Properties.
* Only Languages: *Fijian*, *French*, *Finnish*.

The result will be the following:
<table>
    <tr>
        <th>Property Name</th>
        <th>Value</th>
        <th>Property Name</th>
        <th>Value</th>
        <th>Number of Languages</th>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>No</td>
        <td>Verb Object</td>
        <td>Yes</td>
        <td>2</td>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>Yes</td>
        <td>Verb Object</td>
        <td>No</td>
        <td>0</td>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>No</td>
        <td>Verb Object</td>
        <td>No</td>
        <td>0</td>
    </tr>
    <tr>
        <td>Subject Verb</td>
        <td>Yes</td>
        <td>Verb Object</td>
        <td>Yes</td>
        <td>0</td>
    </tr>
</table>

## Assumptions
If you don't select any Property / Language / Property-Value the action performed by the search engine is to search without any constraint.
Each Constraint box is independent from the next one: selecting only *Property* constraints, the engine will perform the search through all values for those *Properties* in all available Languages in the dataset.
## Limits
There is a maximum number of properties that can be searched with the *Cross* feature: this limit is of **6** properties per time.
There are limits also on the size of searchable entries: in case your search will overpass the number of allowed by the search engine - usually on very huge datasets/groups - you will be redirected again to the Search Page with a notification on top page asking to add some constraint to the search.