Make network **max.dist** is an arbitrary threshold applied to dissimilarity matrix 

`ig <- make_network(ps, max.dist=0.60, distance = "bray")
 ploNet<- plot_network(ig, ps, color="diet", 
              shape="day",
              line_alpha = 0.15,
              line_weight=0.8, 
              title = NULL)`

Save ploNet with a higher dpi

`ggsave("microbiome_network30to20",device = svg, plot = ploNet, dpi = "retina",
       width = 30, height = 20, units = "cm", path = "Seqs/FoN011/NetworkPorcineMicrobiome/")`
