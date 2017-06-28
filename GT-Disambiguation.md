This page describes how constraint grammar based disambiguation can be used.

If I understand correctly, the lookup output has to be converted into something else with `cg-conv` tool, after which `vislcg3` does the disambiguation. The tools are documented [here](http://beta.visl.sdu.dk/cg3/chunked/cmdreference.html).

    ... | cg-conv --in-fst | vislcg3 ... [some settings here]