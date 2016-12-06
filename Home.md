Welcome to the idr_chipseq wiki!

Check https://sites.google.com/site/anshulkundaje/projects/idr for useful tips and help.

Steps to use the idr scripts at ACCRE

Fastqs will have already been QC'ed, trimmed, and aligned with bwa to genome. 

n.b. Currently, GREAT analysis only works with hg19. If aligned to hg38, other enrichment/pathway approaches will need to be used.

1) convert bams to tagalign with tagalign.convert.pl

The following steps use a sample file to correctly link inputs to ChIPs and to link replicates for pooling. test.sample.file.txt gives an example of the layout, but the format might need to change per experiment, which could necessitate some code changes in the following perl scripts. 

2) call peaks on individual replicates --> spp.wrapper.pl

3) call peaks on pooled replicates --> pooled.replicates.spp.wrapper.pl

3) call peaks on pseudoreplicates of individual replicates --> pseudorep.spp.wrapper.pl

4) create pseudoreplicates of pooled data and call peaks --> pooled.pseudo.spp.wrapper.pl

5) idr analysis on original replicates --> idr.org.rep.spp.pl

7) idr analysis on self-pseudoreplicates --> idr.selfPseudo.rep.spp.pl

8) idr analysis on pooled-pseudoreplicates --> pooled.pseudo.spp.wrapper.pl

9) getting thresholds to truncate peak lists --> From the idr googledoc

If you started with ~150 to 300K relaxed pre-IDR peaks for large genomes (human/mouse), then threshold of 0.01 or 0.02 generally works well. If you started with < 100K pre-IDR peaks for large genomes (human/mouse), then threshold of 0.05 is more appropriate. This is because the IDR sees a smaller noise component and the IDR scores get weaker. This is typically for use with peak callers that are unable to be adjusted to call large number of peaks (eg. PeakSeq or QuEST)

Each of these comparisons will give us a certain number of peaks that pass their respective IDR thresholds. We will refer to them as follows
ORIGINAL REPLICATE THRESHOLD
numPeaks_Rep1_Rep2=$( awk '$11 <= 0.01 {print $0}' /consistency/reps/chipSampleRep1_VS_chipSampleRep2-overlapped-peaks.txt | wc -l )
numPeaks_Rep1_Rep3=$( awk '$11 <= 0.01 {print $0}' /consistency/reps/chipSampleRep1_VS_chipSampleRep3-overlapped-peaks.txt | wc -l )
numPeaks_Rep2_Rep3=$( awk '$11 <= 0.01 {print $0}' /consistency/reps/chipSampleRep2_VS_chipSampleRep3-overlapped-peaks.txt | wc -l )

We pick the maximum value out of these 3. Lets call it 'max_numPeaks_Rep'

SELF-CONSISTENCY THRESHOLDS
numPeaks_Rep1_pr=$( awk '$11 <= 0.02 {print $0}' /consistency/selfPseudoReps/chipSampleRep1.pr1_VS_chipSampleRep1.pr2-overlapped-peaks.txt | wc -l )
numPeaks_Rep2_pr=$( awk '$11 <= 0.02 {print $0}' /consistency/selfPseudoReps/chipSampleRep2.pr1_VS_chipSampleRep2.pr2-overlapped-peaks.txt | wc -l )
numPeaks_Rep3_pr=$( awk '$11 <= 0.02 {print $0}' /consistency/selfPseudoReps/chipSampleRep3.pr1_VS_chipSampleRep3.pr2-overlapped-peaks.txt | wc -l )

10) flagging replicates for low consistency

Typically the self-consistency thresholds for all the original replicates should be reasonably similar (within a factor of 2).
Also, max_numPeaks_Rep (comparing original replicates) and numPeaks_Rep0 (comparing pooled-pseudoreplicates) should be similar (within a factor of 2).
We typically flag datasets that fail both the above mentioned criteria. We also flag datasets that fail either one of these criteria by a significant margin (i.e the above ratios are significantly >> 2).
You should refer back to the strand cross-correlation based quality metrics, sequencing depth differences and library complexity metrics for the replicates as this can further support data quality problems.

11) final set of peak calls

You can now generate a conservative and an optimal final set of peak calls for the dataset chipSample

For the conservative set
- Sort the peaks in chipSampleRep0_VS_controlSampleRep0.regionPeak.gz by the signal.value (or p.value or q.value depending on what you used to rank the peaks in the IDR analysis) column (column 7 is signal.value) in descending order
- Pick the top max_numPeaks_Rep peaks
zcat chipSampleRep0_VS_controlSampleRep0.regionPeak.gz | sort -k7nr,7nr | head -n [max_numPeaks_Rep] | gzip -c > spp.conservative.chipSampleRep0_VS_controlSampleRep0.regionPeak.gz







