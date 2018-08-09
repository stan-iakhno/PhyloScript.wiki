###  R script to obtain abundancies cartoons
### Cull out non-bacterial taxa
`ps`

`ps.bact<-subset_taxa(ps, Kingdom=="Bacteria")`

### agglomerate at family tax rank
`ps.agg<-tax_glom(ps.bact, 
                 taxrank="Phylum", 
                 NArm=TRUE, 
                 bad_empty=c(NA, "", " ", "\t"))`

#### prune baseline diet, sampling site (organ), and day
`ps.bact.agg.2g <- prune_samples(sample_data(ps.agg)$organ == "ORGAN", ps.agg)`

`ps.bact.agg.2g <- subset_samples(ps.bact.agg.2g, diet != "baseline")`

### Make relative abundances

`top20 <- names(sort(taxa_sums(ps.bact.agg.2g), decreasing=TRUE))[1:20]`

`ps.top20 <- transform_sample_counts(ps.bact.agg.2g, function(OTU) OTU/sum(OTU))`

`ps.top20 <- prune_taxa(top20, ps.top20)`

### Plot

`p <- plot_bar(ps.top20, 
              x="sample", 
              fill="Phylum", 
              title = "Relative abundances at phylum level" ) + 
  facet_wrap(~diet+day+organ,nrow =2, scales="free_x")+ 
  theme(plot.title = element_text(hjust = 0.5))`
### Sanity check

`p`

### Save as png

`ggsave("16_phyla.png", plot = p, device = "png", width = 30, height =14, units = "cm",
       dpi = "retina")`       
