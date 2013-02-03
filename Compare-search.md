## Which question does the *Compare* search answer to?

Looking at several - up to **6** - languages, which property-values are in common and which ones are not?

## Example:
Now we add some Language Contraints selecting from the Languages box **Fijian** and **French**.
[[http://s9.postimage.org/aa6yvzmrz/Screen_Shot_2013_02_03_at_12_07_26_PM.png]]

Select the **Compare** radio button from the *Language* box and click **Search**
[[http://s7.postimage.org/orrq323nf/Screen_Shot_2013_02_03_at_3_15_48_PM.png]]

CONSTRAINTS:
* Only Languages: *Fijian*, *French*.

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
      <th colspan="3">Properties in Common</th>
    </tr>
    <tr>
      <th colspan="2">Property Name</th>
      <th>Property Value</th>
    </tr>
    <tr>
      <td colspan="2">Adjective Degree</td>
      <td>Yes</td>
    </tr>
    <tr>
      <th colspan="3">Properties not in Common</th>
    </tr>
    <tr>
        <th>Property Name</th>
        <th>Fijian</th>
        <th>French</th>
    </tr>
    <tr>
        <td>Verb Object</td>
        <td>No</td>
        <td>Yes</td>
    </tr>
</table>

## Assumptions
If you don't select any Property / Language / Property-Value the action performed by the search engine is to search without any constraint.
Each Constraint box is independent from the next one: selecting only *Property* constraints, the engine will perform the search through all values for those *Properties* in all available Languages in the dataset.
## Limits
There is a maximum number of languages that can be compared: this limit is of **6** languages per time.
There are limits also on the size of searchable entries: in case your search will overpass the number of allowed by the search engine - usually on very huge datasets/groups - you will be redirected again to the Search Page with a notification on top page asking to add some constraint to the search.