## Example initialization and use of the FragmentFingerprinter
At this point, an example of how to use the library should be given.
To create an example, the 15 most represented functional groups of 407270 natural products were identified from the coconut database. These 15 identified functional groups were set as user-defined key fragments. Then, the functional groups of the example molecule veratrum aldehyde were identified. Based on these key fragments and molecule fragments, the bit and count fingerprint was generated.

1. The first step is to define the user-defined key fragments and pass them to the fingerprinter during initialization. Below is a small example presented:
<br> _user-defined key fragments of the most represented 15 functional groups in 407270 natural products_<br>
<code> ArrayList<String> tmpKeyFragments = new ArrayList<>();
<br>tmpKeyFragments.add("[H]OC");
<br>tmpKeyFragments.add("&ast;O&ast;");
<br>tmpKeyFragments.add("[H]Oc);
<br>tmpKeyFragments.add("C=C");
<br>tmpKeyFragments.add("&ast;OC(&ast;)=O");
<br>tmpKeyFragments.add("&ast;n(&ast;)&ast;");
<br>tmpKeyFragments.add("*C(=O)N(*)*");
<br>tmpKeyFragments.add("*OCO*");
<br>tmpKeyFragments.add("*o*");
<br>tmpKeyFragments.add("O=[cH2]");
<br>tmpKeyFragments.add("*C(*)=O");
<br>tmpKeyFragments.add("*C(=O)O[H]");
<br>tmpKeyFragments.add("*N(*)*");
<br>tmpKeyFragments.add("*F");
<br>tmpKeyFragments.add("*N(*)[H]"); </code>
<br> _initialiation the fingerprinter with the key fragments_<br>
 <code>FragmentFingerprinter tmpFragmentFingerprinter = new FragmentFingerprinter(tmpKeyFragments); </code>
2. Next, molecule fragments are defined and passed to the respective method for generating the bit or count fingerprint.
<br>_molecule fragments (here: functional groups of veratrum aldehyde)_<br>
<code> <br>ArrayList<String> tmpMoleculeFragments = new ArrayList<>();
<br>tmpMoleculeFragments.add("*C("*")=O");
<br>tmpMoleculeFragments.add("*O*");
<br>tmpMoleculeFragments.add("*Cl");  </code>
<br> _method call to create the bit fingerprint_<br>
<code>IBitFingerprinter tmpBitFingerprint = tmpFragmentFingerprinter.getBitFingerprint(tmpMoleculeFragments);
 tmpBitFingerprint.cardinality(); // returns 2: the number of positive bits.  </code>
<br> _method call to create the count fingerprint_<br>
<code>ICountFingerprinter tmpCountFingerprint = tmpFragmentFingerprinter.getCountFingerprint(tmpMoleculeFragments);
tmpCountFingerprint.getCount(5) // returns 1: the count value in position 5. The frequency for the fragment CC is one, because it is present in the molecule fragment list only once. 







