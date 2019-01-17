``cbPalette<-c('#8dd3c7','#ffffb3','#bebada','#fb8072','#80b1d3','#fdb462',``
             ``'#b3de69','#fccde5','#d9d9d9','#bc80bd','#ccebc5','#ffed6f',``
             ``'#a6cee3','#1f78b4','#b2df8a','#33a02c','#fb9a99','#e31a1c',``
             ``'#fdbf6f','#ff7f00','#cab2d6','#6a3d9a','#ffff99','#b15928',``
             ``'#1b9e77','#d95f02','#7570b3','#e7298a','#a6cee3','#1f78b4',``
             ``'#b2df8a','#33a02c','#fb9a99','#e31a1c','#b3de69','#fccde5','#d9d9d9','#bc80bd','#ccebc5','#ffed6f',``
             ``'#fdbf6f','#ff7f00','#cab2d6','#6a3d9a','#ffff99','#b15928',``
             ``'#8dd3c7','#ffffb3','#bebada','#fb8072','#80b1d3','#fdb462',``
             ``'#fdbf6f','#ff7f00','#cab2d6','#6a3d9a','#ffff99','#b15928')``
``saveRDS(cbPalette, "custom_colour_scheme.rds")``

``top20 <- names(sort(taxa_sums(ps_fon4_agg), decreasing=T))[1:40]``
``ps.top20 <- transform_sample_counts(ps_fon4_agg, function(OTU) OTU/sum(OTU))``
``ps.top20 <- prune_taxa(top20, ps.top20)``

``plot_bar(ps.top20,  fill = "Genus") + ``
  ``facet_wrap(~diet, scales="free_x") + ``
  ``geom_bar(aes(fill=Genus), stat="identity", position="stack") +``
  ``scale_fill_manual(values=cbPalette)``
  `scale_size(range=c(5,15), guide="none")`