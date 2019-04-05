`sequences <- colnames(psp@otu_table) `
`at <- NULL `
`as.data.frame(at) `
`taxanomic <- cbind(at,psp@tax_table) `
`taxanomic <- as.data.frame(taxanomic) `
`taxanomic$Genus <- rownames(taxanomic)`



`library(DECIPHER) `
`library(abind) #constructor `
`d <- taxanomic$Genus `
`d `
`z <- DNAStringSet(x=d, start=NA, end=NA, width=NA, use.names=TRUE) `
`z `
`names(z) <- rownames(taxanomic) # This propagates to the tip labels of the tree `
`alignment <- AlignSeqs(DNAStringSet(z), anchor=NA)`
`saveRDS(alignment,"ali.rds")`
`library(phangorn) `
`phang.align <- phyDat(as(alignment, "matrix"), type="DNA") `
`dm <- dist.ml(phang.align) `
`treeNJ <- NJ(dm) # Note, tip order != sequence order `
`fit = pml(treeNJ, data=phang.align)`

`#negative edges length changed to 0! `
`fitGTR <- update(fit, k=4, inv=0.2) `
`fitGTR <- optim.pml(fitGTR, model="JC") `
`#merge into the source Phyloseq object the tree was obtained from `
`library(phyloseq) `
`saveRDS(fitGTR ,"fitGTR.rds")`

`ps200kNoMockTreeOpt <-merge_phyloseq(ps200kNoMock,fitGTRopt$tree)`

`saveRDS(ps200kNoMockTree,"ps200kNoMockTree.rds")`


`if (!requireNamespace("BiocManager", quietly = TRUE))`
  `install.packages("BiocManager")`
`BiocManager::install("ggtree", version = "3.8")`
`version()`
`version`


`firmicutes_200k_ds<-subset_samples(ps200kNoMockTreeOpt, Phylum == "")`
`noFirmNoBact<-subset_taxa(ps200kNoMockTreeOpt, Phylum!="p__Bacteroidetes")`
`noFirmNoBact<-subset_taxa(noFirmNoBact, Phylum!="p__Firmicutes")`
`#agglomerate`
`ps.200k.agg.family<-tax_glom(ps.200k.agg, `
                 `taxrank="Family", `
                 `NArm=TRUE, `
                 `bad_empty=c(NA, "", " ", "\t")) `

`packageVersion("phyloseq")`
`library("ggplot2"); packageVersion("ggplot2")`
`head(phy_tree(ps200kNoMockTree)$node.label, 10)`
`ntaxa(ps200kNoMockTree)`












`psmelt_df<-psmelt(ps.200k.agg.family)`



`plot_tree(subset_taxa(ps200kNoMockTreeOpt, Phylum=="p__Bacteroidetes",`
                      `size="abundance",`
                      `color=psmelt_df$Kingdom,method= "treeonly", base.spacing=0.1),`
          `plot.margin=0.1, ladderize="left")+ `
  `coord_polar(theta="y") +`
  `labs(title="Bacteroidetes")`





`plot_tree(ps20)`

`plot_tree(ps.200k.agg.family,`
          `label.tips=psmelt_df$Family,`
          `plot.margin=0.1, ladderize="left")+ `
  `coord_polar(theta="y") +`
  `labs(title="other bacterial phyla")`


`data(chiroptera)`
`groupInfo <- split(chiroptera$tip.label, gsub("_\\w+", "", chiroptera$tip.label))`
`chiroptera <- groupOTU(chiroptera, groupInfo)`


`ggtree(ps.200k.agg.family ,layout='circular') +`
`#  geom_tiplab(size=1, aes(angle=angle)) +`
  `geom_tiplab2(mapping = aes(colour= taxa_names()))`

`str(chiroptera)`
`fitGTRopt$tree$Nnode`

`groupInfo <- split(chiroptera$tip.label, gsub("_\\w+", "", chiroptera$tip.label))`
`chiroptera <- groupOTU(chiroptera, groupInfo)`
`ggtree(chiroptera, aes(color=group), layout='circular') + geom_tiplab(size=1, aes(angle=angle))`


`library(ggplot2)`
`library(ape)`
`library(ggtree)`

`annotated_tree <- ggtree(tree,`
                         `layout = layout,`
                         `color = tree_color,`
                         `size = line_width) %<+% metadata_df +`
  `geom_tippoint(aes(color = !! sym(color_variable)),`
                `size = tippoint_size) +`
  `geom_tiplab2(aes(label = !! sym(label_variable)),`
               `offset = label_offset,`
               `size = label_size) +`
  `scale_color_manual(values = palette)`













