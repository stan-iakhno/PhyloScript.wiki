`#toying with a class-shrinked ps df`
`ps.200k.agg.class<-tax_glom(ps.200k.agg, `
                             `taxrank="Class", `
                             `NArm=TRUE, `
                             `bad_empty=c(NA, "", " ", "\t"))`
`taxtab_df_family<-as.data.frame(ps.200k.agg.family@tax_table)`
`ps.200k.agg.family@phy_tree$tip.label <-paste0(taxtab_df_family$Order,taxtab_df_family$Family)`
`ps.200k.agg.family@phy_tree$tip.label`
`melt_200k_family <- psmelt(ps.200k.agg.family)`
  `ggtree(ps.200k.agg,layout='circular', branch.length = "none") +`
   `#geom_tiplab(size=2, aes(angle=angle, color=)) +`
  `geom_tiplab2(size=10)`
