`#toying with a class-shrinked ps df`
`ps.200k.agg.class.opt<-tax_glom(ps200kNoMockTreeOpt, `
                             `taxrank="Class", `
                             `NArm=TRUE, `
                             `bad_empty=c(NA, "", " ", "\t"))`
`taxtab_df_class.opt<-as.data.frame(ps.200k.agg.class.opt@tax_table)`
`ps.200k.agg.class.opt@phy_tree$tip.label <-paste0(taxtab_df_class.opt$Phylum,taxtab_df_class.opt$Class)`
`ps.200k.agg.class.opt@phy_tree$tip.label`
`melt_200k_class.opt <- psmelt(ps.200k.agg.class.opt)`
  `ggtree(ps.200k.agg.class.opt,layout='circular', branch.length = "none") +`
   `#geom_tiplab(size=2, aes(angle=angle, color=)) +`
  `geom_tiplab2(size=4)`
  `melt_200k_class.opt$`
  
    
    `ps200kNoMockTree`
  `# Transform data to proportions as appropriate for Bray-Curtis distances`
  `ps.prop <- transform_sample_counts(ps200kNoMockTree, function(otu) otu/sum(otu))`
  `ord.nmds.bray <- ordinate(ps.prop, method="DPCoA", distance="wunifrac")`
  `#ord.nmds.bray <- ordinate(ps.prop, method="NMDS", distance="bray")`
  `#ps200kNoMockTreeOpt@sam_data$samp_day<-factor(ps200kNoMockTreeOpt@sam_data$samp_day, `
                                                `labels = c("baseline", "week 1", "week 2"))`
  `#is.factor(ps200kNoMockTreeOpt@sam_data$samp_day)`
  `#ps200kNoMockTreeOpt@sam_data$samp_day`
  `plot_ordination(ps.prop, ord.nmds.bray, color="feed", label = "samp_day", title="PCA w/unifrac")  `
  
  `ps200kNoMockTreeOptCLR<-ps200kNoMockTreeOpt`
  `ps200kNoMockTreeOptCLR<-transform(ps200kNoMockTreeOpt, 'compositional')`