# When should bilingual search leave a word alone?

*Tal Savir · Product engineering notes*

Someone types **קמרון** into a media directory. The directory contains two fictional publications, *Cameron* and *Camaron*. Which one should the search select?

My answer is neither. Keep the word in the search box and let the user narrow the results.

That choice matters because a CRM filter changes who appears on a list. If the system silently picks Cameron, someone building a press list may never know that Camaron was an option. A plausible result can make a bad decision surprisingly hard to spot.

## Where automatic filters earn their place

Consider **כתבי נדל״ן בכלכליסט**, roughly “real estate reporters at Calcalist.” A useful search can turn three pieces of the phrase into visible filters.

| Input | Meaning | Filter |
| --- | --- | --- |
| כתבי | Reporters | Role |
| נדל״ן | Real estate | Coverage area |
| בכלכליסט | At Calcalist | Publication |

The last word includes a Hebrew preposition attached directly to the publication name. Matching only whole directory entries misses it. Stripping the first letter of every word that begins with ב would create a different problem. That letter can be part of a name.

A practical design is to check the full name first, then consider a shorter form against a known directory. Treat a verified alias as stronger evidence than a resemblance in sound. When a phonetic match points to two different publications, preserve the original text.

## What the interface should show

For a clear match, I’d show removable filters next to the original query. For קמרון, I’d offer both publications as suggestions with no preselection. That makes the uncertainty visible and gives the user a way to resolve it.

There’s a cost. Keeping free text may return no results if the underlying search only compares literal strings. Measuring how often the parser avoids a wrong choice tells only half the story.

## An experiment worth running

I’d start with a fictional directory and 100 labeled queries, split evenly across exact names, Hebrew prefixes, known aliases, unambiguous transliterations and ambiguous names. Include unfamiliar publications in the final evaluation. Have two bilingual readers label the expected filters and remaining text independently, then resolve disagreements before looking at system output.

Compare three configurations on the same queries.

1. Exact names only.
2. Exact names plus prefix handling and verified aliases.
3. The second configuration plus phonetic matching with an ambiguity check.

For each group, publish counts for correct full parses, incorrect publication selections and cases where the intended publication appears in the first five results. For ambiguous queries, report how often the system selected a publication without enough evidence. Show the actual failures alongside the totals.

This is a proposed experiment. The examples describe design choices and test cases. They don’t establish the accuracy of the system in everyday use.
