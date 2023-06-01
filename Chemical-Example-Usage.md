## Chemical Example Usage

The intended use case of the fragment fingerprinter functionality is to encode the presence and absence of substructures in a given molecule that result from a molecular fragmentation study, i.e. the algorithmic extraction of specific substructures from input molecules. These substructures are automatically extracted and can be represented by different string-based molecular structure encodings, like SMILES or InChI. Other key-based substructure fingerprint functionalities require SMARTS strings as inputs and are therefore not as ubiquitously applicable as the fragment fingerprint for this purpose. 
<br></br>
<br>In the following, a molecular structure data set is imported that contains 100 natural products with a naphthalene substructure taken from the COCONUT natural products database. These are fragmented using the CDK ExhaustiveFragmenter functionality that breaks single non-ring bonds in input molecules to generate fragments. The resulting fragments are collected together with their fraquencies as unique SMILES representations. Fragments that occur more than two times are then used to initialise the fragment fingerprinter. At the end, the "naphthalene-derivatives exhaustive fragmenter fingerprint" is generated for 3-hydroxy-2-naphthoic acid.

<code>InputStream tmpInputStream = new FileInputStream("\\path\\to\\coconut_naphthalene_substructure_search_result.sdf");
IteratingSDFReader tmpSDFReader = new IteratingSDFReader(tmpInputStream, SilentChemObjectBuilder.getInstance());
//This fragmentation scheme simply breaks single non-ring bonds.
ExhaustiveFragmenter tmpFragmenter = new ExhaustiveFragmenter();
//Default would be 6 which is too high for the short side chains in the input molecules
tmpFragmenter.setMinimumFragmentSize(1);
//ExhaustiveFragmenter has a convenience method .getFragments() that returns the generated fragments already as
// unique SMILES strings, but to be explicit here, the fragments are retrieved as atom containers and unique
// SMILES strings created in a second step. Also note that any other string-based molecular structure representation
// like InChI could be used instead, but it should be canonical.
SmilesGenerator tmpSmiGen = new SmilesGenerator(SmiFlavor.Unique);
HashMap<String, Integer> tmpFrequenciesMap = new HashMap<>(50, 0.75f);
while (tmpSDFReader.hasNext()) {
&nbsp;&nbsp;&nbsp;&nbsp;IAtomContainer tmpMolecule = tmpSDFReader.next();
&nbsp;&nbsp;&nbsp;&nbsp;tmpFragmenter.generateFragments(tmpMolecule);
&nbsp;&nbsp;&nbsp;&nbsp;IAtomContainer[] tmpFragments = tmpFragmenter.getFragmentsAsContainers();
&nbsp;&nbsp;&nbsp;&nbsp;for (IAtomContainer tmpFragment : tmpFragments) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;String tmpSmilesCode = tmpSmiGen.create(tmpFragment);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if (tmpFrequenciesMap.containsKey(tmpSmilesCode)) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tmpFrequenciesMap.put(tmpSmilesCode, tmpFrequenciesMap.get(tmpSmilesCode) + 1);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;} else {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tmpFrequenciesMap.put(tmpSmilesCode, 1);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}
}
//Printing size of fragment set and all the fragment SMILES with their frequencies
System.out.println(tmpFrequenciesMap.keySet().size());
for (String tmpFragmentSmilesCode : tmpFrequenciesMap.keySet()) {
&nbsp;&nbsp;&nbsp;&nbsp;System.out.println(tmpFragmentSmilesCode + ": " + tmpFrequenciesMap.get(tmpFragmentSmilesCode));
}</code>
<br></br>
<br>Output:
<br>28
<br>BrC1=CC=CC=2C=CC=CC12: 4
<br>BrC=1C=CC2=CC(O)=CC=C2C1: 1
<br>OC1=C\[CH\]\(OC\)=CC=2C=CC=CC12: 1
<br>BrC1=CC=CC2=[C]C=CC=C12: 1
<br>BrC1=CC=CC=2C=[C]C=CC12: 1
<br>O=CC: 1
<br>O\[NH\](O)[CH]1=CC=CC=2C=CC=CC21: 1
<br>O=CCl: 1
<br>OC=1C=CC=2C=CC=CC2C1: 6
<br>BrC1=CC=CC=2C=C(C=CC12)C: 1
<br>ON=[CH3]: 2
<br>ONO: 3
<br>OC1=CC=CC=2C=CC=CC12: 4
<br>NC1=CC=CC=2C=CC=CC12: 1
<br>O=C[CH]1=CC=CC=2C=CC=CC21: 2
<br>O=CO: 8
<br>ON=C: 1
<br>O=\[S\](=O)O: 5
<br>C=1C=CC=2C=CC=CC2C1: 20
<br>C=1C=CC=2C=C(C=CC2C1)C: 2
<br>OC1=CC=CC=2C1=CC=CC2C: 1
<br>O=N[CH]1=CC=C(O)C=2C=CC=CC21: 1
<br>OC=1C=2C=CC=CC2C=CC1C: 1
<br>[CH2][CH]=1C=CC=2C=CC=CC2C1: 1
<br>BrC1=CC=CC=2C1=CC=CC2C: 1
<br>OC1=CC=C(O)C=2C=CC=CC12: 2
<br>C=1C=CC2=C(C1)C=CC=C2C: 1
<br>O=COC: 1

<code>//Collecting fragments that appear at least 2 times
List<String> tmpFragmentsList = new ArrayList<>(28);
for (String tmpFragment : tmpFrequenciesMap.keySet()) {
&nbsp;&nbsp;&nbsp;&nbsp;if (tmpFrequenciesMap.get(tmpFragment) > 2) {
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;tmpFragmentsList.add(tmpFragment);
&nbsp;&nbsp;&nbsp;&nbsp;}
}
//Initialising fingerprinter
FragmentFingerprinter tmpNaphthaleneFingerprinter = new FragmentFingerprinter(tmpFragmentsList);
System.out.println(tmpNaphthaleneFingerprinter.getSize());</code>

Output: 7

Only 7 out of the 28 fragments appear more than 2 times and are included in the fingerprint (see above).

<code>//Parsing 3-hydroxy-2-naphthoic acid, fragmenting it, and creating its fingerprint
String tmpCNP0437667SmilesString = "O=C(O)C1=CC=2C=CC=CC2C=C1O"; //3-hydroxy-2-naphthoic acid
SmilesParser tmpSmiPar = new SmilesParser(SilentChemObjectBuilder.getInstance());
tmpFragmenter.generateFragments(tmpSmiPar.parseSmiles(tmpCNP0437667SmilesString));
IAtomContainer[] tmpFragments = tmpFragmenter.getFragmentsAsContainers();
List<String> tmpCNP0437667Fragments = new ArrayList(10);
for (IAtomContainer tmpFragment : tmpFragments) {
&nbsp;&nbsp;&nbsp;&nbsp;tmpCNP0437667Fragments.add(tmpSmiGen.create(tmpFragment));
}
IBitFingerprint tmpCNP0437667BitFP = tmpNaphthaleneFingerprinter.getBitFingerprint(tmpCNP0437667Fragments);
for (int i = 0; i < tmpNaphthaleneFingerprinter.getSize(); i++) {
&nbsp;&nbsp;&nbsp;&nbsp;System.out.println(tmpNaphthaleneFingerprinter.getBitDefinition(i) + ": " + tmpCNP0437667BitFP.get(i));
}</code>

Output:
<br>BrC1=CC=CC=2C=CC=CC12: false
<br>OC=1C=CC=2C=CC=CC2C1: true
<br>ONO: false
<br>OC1=CC=CC=2C=CC=CC12: false
<br>O=CO: true
<br>O=[S](=O)O: false
<br>C=1C=CC=2C=CC=CC2C1: false
<br></br>
<br>3-hydroxy-2-naphthoic acid contains the formic acid and the naphthol fragments. It does not produce a naphthalene fragment because the hydroxy fragment is too small to be considered on its own, according to the CDK ExhaustiveFragmenter.