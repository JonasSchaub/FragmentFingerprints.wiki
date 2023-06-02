## General Example Usage
At the very basic level, the fragment fingerprinter is a simple string matching-based functionality for creating bit and count vectors based on a set of initialisation strings that the fingerprinter checks given sets of strings for.
<br></br>
<br>The following illustrates this with a basic example:
<br></br>

<code>List<String> tmpInitialisationStrings = List.of("Hannah", "Sam", "John", "Hugo", "Tim");
//Initialising the fingerprinter with the list of names
FragmentFingerprinter tmpFingerprinter = new FragmentFingerprinter(tmpInitialisationStrings);
//Creating a set of names to generate a fingerprint for
List<String> tmpMyPartyPeople = List.of("Hugo", "Hannah", "Sam", "Maria");
//Generating the bit fingerprint
IBitFingerprint tmpMyPartyPeopleFP = tmpFingerprinter.getBitFingerprint(tmpMyPartyPeople);
System.out.println(tmpMyPartyPeopleFP.cardinality());
</code>

Output: 3
<br>I.e. 3 positive bits in the fingerprint. Maria is ignored since she was not part of the initialisation set.

<code>System.out.println(tmpMyPartyPeopleFP.asBitSet().toString());</code>

Output: {0, 1, 3}
<br>Hannah is represented by position 0, Sam by position 1, and Hugo by position 3 in the fingerprint and these positions are positive in the bit fingerprint.

<code>//Printing the bit definitions and whether they are positive or not in the "party" set of names
for (int i = 0; i < tmpFingerprinter.getSize(); i++) {
&nbsp;&nbsp;&nbsp;&nbsp;System.out.println(tmpFingerprinter.getBitDefinition(i) + ": " + tmpMyPartyPeopleFP.get(i));
}</code>

Output:
<br>Hannah: true
<br>Sam: true
<br>John: false
<br>Hugo: true
<br>Tim: false
