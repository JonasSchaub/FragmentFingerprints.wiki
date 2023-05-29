## Example initialization and use of the FragmentFingerprinter
At this point, an example of how to use the library should be given.

1. The first step is to define the user-defined key fragments and pass them to the fingerprinter during initialization. Below is a small example presented:
<br> _user-defined key fragments_<br>
<code> ArrayList<String> tmpKeyFragments = new ArrayList<>();
<br>tmpKeyFragments.add("[H]OC");
<br>tmpKeyFragments.add("CCCC");
<br>tmpKeyFragments.add("c1ccc(cc1)C");
<br>tmpKeyFragments.add("C");
<br>tmpKeyFragments.add("c1ccc2c(c1)CCC3C2CCC4(C)CCCC34");
<br>tmpKeyFragments.add("CC");
<br>tmpKeyFragments.add("O=CC=C"); </code>
<br> _initialiation the fingerprinter with the key fragments_<br>
 <code>FragmentFingerprinter tmpFragmentFingerprinter = new FragmentFingerprinter(tmpKeyFragments); </code>
2. Next, molecule fragments are defined and passed to the respective method for generating the bit or count fingerprint.
<br>_molecule fragments_<br>
<code> <br>ArrayList<String> tmpMoleculeFragments = new ArrayList<>();
<br>tmpMoleculeFragments.add("CC");
<br>tmpMoleculeFragments.add("C=C");
<br>tmpMoleculeFragments.add("O=CC=C");  </code>
<br> _method call to create the bit fingerprint_<br>
<code>IBitFingerprinter tmpBitFingerprint = tmpFragmentFingerprinter.getBitFingerprint(tmpMoleculeFragments);
 tmpBitFingerprint.cardinality(); // returns 2: the number of positive bits.  </code>
<br> _method call to create the count fingerprint_<br>
<code>ICountFingerprinter tmpCountFingerprint = tmpFragmentFingerprinter.getCountFingerprint(tmpMoleculeFragments);
tmpCountFingerprint.getCount(5) // returns 1: the count value in position 5. The frequency for the fragment CC is one, because it is present in the molecule fragment list only once. 







