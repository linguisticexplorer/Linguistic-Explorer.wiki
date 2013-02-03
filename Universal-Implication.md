# Universal Implication overview

## Which question does the *Universal Implication* search answer to?

Which language that has some property-value - *antecedent side* - also has another property-value - *consequent side*?

## Explanation:

If you want to search for some relationship of a property-value with another property-value the Implication search might be the right search to do.

## Example:
Whichever language has no Subject Verb ( *No* value) word order also has Adjective Degree ( *Yes* value)?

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
</table>

In the dataset above two languages has the combination
```
Subject Verb:No ==> Adjective Degree:Yes
```
The resulting languages are: Fijian and French.

But, in general, you might want to ask something like:
### Can I see all possible implications in the dataset (or a part of it)?

Of course the *Universal Implication* search can do this, and for the following dataset:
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
        <td>Adjective Degree : Yes</td>
        <td>2</td>
        <td>French, Fijian</td>
    </tr>
    <tr>
        <td>Adjective Degree : Yes</td>
        <td>Subject Verb : No</td>
        <td>2</td>
        <td>French, Fijian</td>
    </tr>
    <tr>
        <td>Adjective Degree : No</td>
        <td>Subject Verb : Yes</td>
        <td>1</td>
        <td>Faroese</td>
    </tr>
</table>

As you can see in the result of the *Universal Implication*, the first two rows describe the same property-values combination but with *antecedent* and *consequent* switched.
The third row instead shows an *Universal Implication* results that works only in one way.

## Scoping the search
The *Universal Implication* search performed above, on the entire dataset, can be done in Terraling just selecting the [[Both Implication]] option.
If you're interested to scope instead only on one side of the search, have a look to the [[Antecedent Implication]] or the [[Consequent Implication]] pages.
As last option, you can find all the possible combinations that work on both ways, like the first two rows of the result above, using the [[Double Both Implication]].
### Note!
Both [[Antecedent Implication]] and [[Consequent Implication]] will have the same result of the [[Both Implication]] if no constraints are set.

N.B. The property values in the dataset are set only for the purpose of the explanation so they do not correspond necessary to the ones in Terraling.