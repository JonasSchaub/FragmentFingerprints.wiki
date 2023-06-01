## Example initialization and usage of the FragmentFingerprinter
To create an example, the 20 most frequently represented functional groups of 407270 natural products were previously identified using the ErtlFunctionalGroupsFinder [1] functionality. The natural products were obtained from the COCONUT database [2]. These 20 identified functional groups are set as user-defined key fragments for the fingerprint (dimensionality = 20). Then, the functional groups of the example molecule veratrum aldehyde are identified. Based on these key fragments and molecule fragments, the bit and count fragment fingerprints are generated.

1. The first step is to define the user-defined key fragments and pass them to the fingerprinter during initialization:
<br></br>
<br><code>//user-defined key fragments of the 20 most frequently identified functional groups in 407270 COCONUT natural products<br>
<br>ArrayList<String> tmpKeyFragments = new ArrayList<>(20);
<br>tmpKeyFragments.add("[H]OC");
<br>tmpKeyFragments.add("&ast;O&ast;");
<br>tmpKeyFragments.add("[H]Oc);
<br>tmpKeyFragments.add("C=C");
<br>tmpKeyFragments.add("&ast;OC(&ast;)=O");
<br>tmpKeyFragments.add("&ast;n(&ast;)&ast;");
<br>tmpKeyFragments.add("&ast;C(=O)N(&ast;)&ast;");
<br>tmpKeyFragments.add("&ast;OCO&ast;");
<br>tmpKeyFragments.add("&ast;o&ast;");
<br>tmpKeyFragments.add("O=[cH2]");
<br>tmpKeyFragments.add("&ast;C(&ast;)=O");
<br>tmpKeyFragments.add("&ast;C(=O)O[H]");
<br>tmpKeyFragments.add("&ast;N(&ast;)&ast;");
<br>tmpKeyFragments.add("&ast;F");
<br>tmpKeyFragments.add("&ast;N(&ast;)[H]");
<br>tmpKeyFragments.add("&ast;OC(=O)C=C");
<br>tmpKeyFragments.add("&ast;Cl");
<br>tmpKeyFragments.add("&ast;C(=O)C=C");
<br>tmpKeyFragments.add("[H]N([H])C");
<br>tmpKeyFragments.add("&ast;Br");</code>
<br></br>
<br><code>//initialization the fingerprinter with the key fragments<br>
<br>FragmentFingerprinter tmpFragmentFingerprinter = new FragmentFingerprinter(tmpKeyFragments);</code>
<br></br>

2. Next, molecule fragments are defined and passed to the respective fragment fingerprinter method for generating the bit or count fingerprint:
<br></br>
<br><code>//molecule fragments in a list to create the bit fingerprint (here: functional groups of veratrum aldehyde)<br>
<br>ArrayList<String> tmpMoleculeFragmentsList = new ArrayList<>();
<br>tmpMoleculeFragmentsList.add("&ast;C(&ast;)=O");
<br>tmpMoleculeFragmentsList.add("&ast;O&ast;");
<br>tmpMoleculeFragmentsList.add("&ast;Cl");</code>
<br></br>
<br><code>//method call to create the bit fingerprint<br>
<br>IBitFingerprinter tmpBitFingerprint = tmpFragmentFingerprinter.getBitFingerprint(tmpMoleculeFragmentsList);
<br>tmpBitFingerprint.cardinality(); _//returns 3, the number of positive bits._
<br> tmpFragmentFingerprinter.getBitArray(tmpMoleculeFragmentsList); 
<br> // _returns bit fingerprint of veratrum aldehyde: [0,1,0,0,0,0,0,0,0,0,1,0,0,0,0,0,1,0,0,0]_ </code>
<br></br>
<br><code>//molecule fragments and their frequencies in a HashMap to create the count fingerprint (here: functional groups of veratrum aldehyde and their frequencies)<br>
<br>HashMap<String, Integer> tmpMoleculeFragmentsToFrequenciesMap = new HashMap<>();
<br> tmpMoleculeFragmentsToFrequenciesMap.put("&ast;C(&ast;)=O", 1);
<br> tmpMoleculeFragmentsToFrequenciesMap.put("&ast;O&ast;", 2);
<br> tmpMoleculeFragmentsToFrequenciesMap.put("&ast;Cl", 2);<code>
<br></br>


