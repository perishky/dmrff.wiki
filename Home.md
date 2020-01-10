Welcome to the dmrff wiki!

## Frequently asked questions

1. **How can sample size be calculated for meta-analysed DMRs?** [Answer](https://gist.github.com/perishky/afcfae6db3c75eb4ed7b7a1d85800150) 

2. **Is it okay to exclude CpG sites for a given cohort from a meta-analysis?** 
Yes if the CpG sites are excluded for reasons unrelated to their associations 
with the variable of interest, e.g. it is perfectly valid to exclude CpG sites
due to genetic or technical artefacts or low population variance.

3. **How are p-values adjusted for multiple tests?**
`p.adjust` in the output is simply the `p.value` multiplied by the 
total number of tests performed.  The number of tests is equal to the number 
of regions for which DMR statistics are calculated.  `dmrff` starts by 
identifying all candidate regions, regions covered by CpG sites with EWAS p < 0.05
with consecutive CpG sites at most 500bp apart (these parameters can be modified). 
It then calculates DMR statistics for sub-regions in order to cover the candidate 
DMR with sub-regions with the strongest DMR statistics.  `dmrff` returns just 
this resulting set of sub-regions in the output, not all sub-regions considered.
Consequently it is not possible to count the number of tests or adjust DMR p-values 
for multiple tests using the output.  The number of tests can be calculated by 
dividing the output `p.adjust` by `p.value`.



