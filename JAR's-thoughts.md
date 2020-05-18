I do keep changing what I say and coming up with new ideas... sorry

It looks like this should be very simple. TNU and RCC5 are straightforward ideas and people are using them fruitfully already. Coming up with column headings shouldn't be too hard, coming up with a semantics for them is a bit harder, doing it in RDF is harder yet, and doing it in OWL is harder still, but still feasible I think.

## Use case: alignments

An alignment is a set of relationships or 'articulations'.  Articulations are expressed either pairwise (A and B are related by `<` `=` etc.) or via mutual disjoitness statements (A, B, C, ... are mutually disjoint).  The latter could be expressed by the former, with either redundancy (writing n^2 pairwise articulations) or a distracting and annoying structure (putting A, B, C, ... into an arbitrary well-balanced binary tree with a meaningless `<`, n disjointness statements about fictional unions). I guess this is unclear and I could explain better.

### Speculation about column headings

 * For checklists: Add an 'according to' column to the TNU ('taxonID') table of each data set or Darwin Core archive (DwCA), and populate it with references to sources / authorities, either via URL or via a local identifier pointing into a references list.
* For alignments, create column headings for taxon 1, taxon 2, RCC5 relationship, and something about how somebody came to the conclusion that this is the case.  The rows denote claims (or propositions or relationships), not taxa.  We need a class for claims of this sort.
* Or, you could add columns to a taxon table (taxon A is related to B by RB, to C by RC, and so on).  This is essentially how parentNameUsageId and acceptedNameUsageId work in Darwin Core.

### Technical discussion on semantics

I think the exposition in the end ought to be very simple, but for some reason when I (and others) talk about it I go on and on.

I am sort of purposefully not looking at TCS 1.0.  I should do this eventually...

 * My current favorite personal contribution so far (2020-05-13) is this [box and arrow diagram](https://mumble.net/~jar/tnc/sec-notation.png).
* [TCS issue 1 = Taxon, Taxon Concept and Taxon Name Usage: definitions and relationships](https://github.com/tdwg/tnc/issues/1) opened Aug 2018 closed Oct 2018
 * [Issue 48 = very long thread that I trolled](https://github.com/tdwg/tnc/issues/48)
 * [My very long and pointless blog post](https://odontomachus.wordpress.com/2020/03/22/thoughts-on-taxonrelationshipassertion/)

## Use case 2: Diff/patch

I maintain that alignment and diff/patch are very closely related.

## Use case 3: Nomenclature tracking

I have not looked into this but as I said elsewhere that is not because I think it's unimportant.

## Uncategorized, possibly irrelevant notes

* "Dimitris Koureas is convener of the identifiers task group, Aug 2018;
I did not express interest (or did I?) at the time; I think this is
about the [GUID applicability
statement](https://www.tdwg.org/static/pages/standards/guid-as/tdwg_guid_applicability_statement.pdf),
which I have complained about numerous times (nobody is using LSIDs
but TDWG appears to still recommend them)."

* JAR officially joined the TDWG technical architecture group in Oct 2017, but so far this has just meant attending a few meetings.
