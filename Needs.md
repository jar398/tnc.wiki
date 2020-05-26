Efforts like this (recommending elements of some exchange format) should be based on actual activities that people are currently engaged in, or want to be engaged in but aren't for lack of agreement with related efforts.

## Checklist alignment exchange (where 'taxonomy' is a special kind of checklist)

This is what I (JAR) personally care about right now.

I need to know what URIs go in the columns of my CSV files, and what they "mean" i.e. what other people are going to know about these URIs to help them interpret these files and make more like them.  First, generating alignment and patch files:

   * Simple RCC5 statements - rows that say A and B are related by `=`, `<`, `>`, `<>` (overlap without containingment), `!` (disjoint)
   * Comparison reports (what is different between two checklists and how?)
   * Diff/patch tools - so we can report on and exchange checklist differences in an effective way

Second, specifying what things are so related: 
    * Some formalization of 'sec.'  - a taxon name conjoined with a reference to 
      _some particular source_, with the idea that this is a good way to precisely 'identify' 
      or 'refer to' a taxon or 'taxon concept' (see [TCS 1.0](https://www.tdwg.org/standards/tcs/))

## Circumscription comparisons embedded in the literature

I have not studied this use case or the proposals but it has come up in discussion. I can see how it would be important for answering scientific questions.

 * Reasoning about or indexing nomenclatural history??
    * Greg Whitbread's example (private google doc)?  See 
      [this APNI record](https://biodiversity.org.au/nsl/services/rest/instance/apni/545068)
 * but what does the use case look like? would APNI do an export of some kind? 
   how would it be used? do they care?

## Projects / organizations that might be interested

  * The ASU BioKIC project is doing work in this area with an aim to making taxonomy and checklist polymorphism more manageable for users including conservation efforts and data aggregators
  * [Avibase](https://avibase.bsc-eoc.org/checklist.jsp) does its own alignments between checklist versions
  * [iNaturalist](https://www.inaturalist.org/taxon_changes)) has to detect and cope with changes, which come thick and fast (scalability issue)
  * EOL, Open Tree, and other aggregators could benefit from taxonomy comparison, update, and patch tools

  * [Johan Liljeblad comments on the TDWG TNC](https://github.com/tdwg/tnc/issues/12#issuecomment-628071965): "Since there is not yet a standard for this, we cannot include this kind of information when exporting, e.g. a DwC-A to GBIF. I've worked with this system for over ten years now, and could provide use cases."
  * [Hilmar Lapp](https://github.com/tdwg/tnc/issues/12#issuecomment-628075998): "We need a taxon concept vocabulary within Phyloref, and so far we have been borrowing from the earlier TDWG Taxon Concept and Taxon Name ontologies"
  * Greg Whitebread sees it as important, as does Rich Pyle... if done well this could get use in a lot of different places