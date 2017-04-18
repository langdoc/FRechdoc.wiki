At times some tiers are added into ELAN files just to be used in one study by one person or a small research group. Thereby when opening a file it is possible to find tiers which are not documented in the main template, and which may be somewhat idiosychronic. Often there are reasons why they are set up the way they are, but ELAN itself allows only little documentation of the purposes of these tiers.

Main idea here is that **it has to be possible to understand every tier in ELAN file, and this information needs to be both human and machine readable**. It is not OK just to add a random tier and linguistic type to an ELAN file -- those always have to be specified somehow somewhere, otherwise the files become impossible to use. 

## Niko Partanen

This study on Iźva sibilants is a serious study which leads to a proper larger publication.

    study: izva_sibilants
    documentation: http://nikopartanen.github.io/izva_sibilants
    prefix: sib@
    parent_prefix: ref@
    type_name: sibT
    constraints: Included_In
    time_alignable: true

This is a smaller study which mainly connects to testing few things and setting up some workflows to work with ELAN and Praat in R. This also seems to be a real ongoing change in few Komi Zyrian dialects, so taking a deeper look into it would be good. It is not has "hot" topic as Upper-Sysola o-vowels, but still certainly under-researched.

    study: upperezva_i
    documentation: Abbreviation nisi refers to non-initial-syllable i
    prefix: nisi@
    parent_prefix: ref@
    type_name: nisiT
    constraints: Included_In
    time_alignable: true

