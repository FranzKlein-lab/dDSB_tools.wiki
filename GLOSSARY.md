# Input formats

## Depth per position (dpp)
**Dpp tables** consist of the following columns (by default): chrom, position, norm_depth_plus, norm_depth_minus, mult_plus, mult_minus, depth_plus, depth_minus.  Usually only the first 4 columns are used. (When strand-specific information is not needed, scripts will convert dpp tables to a simplified format, chrom - position - depth.)<br/><br/>
**_chrom_** .. Chromosome id; conversion of e.g. Roman numbers to Arabic numerals is highly recommended.<br/>
**_position_** .. Coordinate (base position), 0-based (starting with 0). In case of '5prime_dpp', only the 5'-ends of the read alignments are reported.<br/>
**_norm_depth_plus/minus_** .. (Multiple-hit) normalized plus (Watson) or minus (Crick) read counts. Normalization occurs in case of multiple-hit alignments by dividing the read counts by the summed number of hits.<br/>
**_mult_plus/minus_** .. Summed number of hits.<br/>
**_depth_plus/minus_** .. Raw (unnormalized) read counts; same as norm_depth_plus/minus in case of unique alignments.<br/><br/>
**Calibrated counts** are obtained by multiplying the (normalized) depths by the corresponding sample-specific calibration factors provided by a different table.<br/><br/>

## Fragment depth (fd)
**Fd tables** consist of the following columns: chrom, start, length, depth.<br/><br/>
**_chrom_** .. Chromosome id; conversion of e.g. Roman numbers to Arabic numerals is highly recommended.<br/>
**_start_** .. 5' position, 0-based (starting with 0).<br/>
**_length_** .. dDSB fragment length including 2 bp from the overhanging ends.<br/>
**_depth_** .. Raw fragment counts (of fragments starting at this position and having the same length).<br/><br/>
**Calibrated counts** are obtained by multiplying the depths by the corresponding sample-specific calibration factors provided by a different table.<br/><br/>