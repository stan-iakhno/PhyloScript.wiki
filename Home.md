###  R script to obtain heat-map of agglomerated ASVs
### prune non-bacterial taxa
ps
ps.bact<-subset_taxa(ps, Kingdom=="Bacteria")

### trimming zeros if sum < 1000
ps.trim100.bact <- prune_taxa(taxa_sums(ps.bact) > 1000, ps.bact)

### agglomerate at family tax rank
ps.agg<-tax_glom(ps.trim100.bact, 
                 taxrank="Family", 
                 NArm=TRUE, 
                 bad_empty=c(NA, "", " ", "\t"))
#### prune baseline diet, sampling site (organ), and day
ps.bact.agg.2gr <- prune_samples(sample_data(ps.agg)$diet != "baseline", ps.agg)
ps.bact.agg.2gr.col <- prune_samples(sample_data(ps.bact.agg.2gr)$organ == "CO", ps.bact.agg.2gr)
ps.bact.agg.2gr.col <- prune_samples(sample_data(ps.bact.agg.2gr.col)$day == "7", ps.bact.agg.2gr.col)

### plot the plot without ordination of taxa
plot_heatmap(ps.bact.agg.2gr.col, taxa.label = "Family", sample.order = "diet" )

### now we want to inform the abundance overview by arranging taxa on the heat-map according to their phylogenetics
### create a df that has all our Family taxa with their amplicon sequences
sequences <- colnames(ps.bact.agg.2gr.col@otu_table)
at <- NULL
as.data.frame(at)
taxanomic <- cbind(at,ps.bact.agg.2gr.col@tax_table)
taxanomic <- as.data.frame(taxanomic)
taxanomic$Genus <- rownames(taxanomic)

