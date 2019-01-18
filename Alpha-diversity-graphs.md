ps
### Subset bacteria 
`ps.bact<-subset_taxa(ps, Kingdom=="Bacteria")`

`ps.bact<-subset_taxa(ps.bact, Family!="Mitochondria")`

`ps.bact<-subset_taxa(ps.bact, Family!="Chloroplast")`

### Calculate alpha diversity with _phyloseq_

`diver <- estimate_richness(ps.bact, measures = c("Observed", "Shannon", "Simpson"))`

### Append day and diet factors to the resulting diversity df

`diver$day <- as.factor(ps.bact@sam_data$day)`

`diver$diet <- as.factor(ps.bact@sam_data$diet)`

`diver$organ <- as.factor(ps.bact@sam_data$organ)`

`diver$sample <- ps.bact@sam_data$sample`

### Subset by organ

`diver.il <- diver[diver$organ == "IL",]`

### Make the body of the plot

`ggplot.col.alph.shan <- ggplot(data = diver.il, aes(x=day, y=Observed, fill=diet)) + geom_boxplot() `

### Add font adjustments
`pl <-ggplot.col.alph.shan + ggtitle("Observed") + `
  `theme(plot.title = element_text(size = 24, hjust =0.5)) +`
  `theme(axis.title.x = element_text(size = 18)) +`
  `theme(axis.title.y = element_text(size = 18, face="bold")) +`
  `theme(axis.text.x = element_text(face="bold", color="#993333", `
                                   `size=16),`
        `axis.text.y = element_text(face="bold", color="#993333", `
                                   `size=16)) +`
  `theme(legend.title = element_text(colour="black", size=18, `
                                    `face="bold", hjust = 0.5))+`
  `theme(legend.text = element_text(colour="black", size=18)) + `
  `facet_wrap(~organ) +`
  `theme(axis.title.y = element_blank())`

### Sanity check

`pl`

### Save as png object on the hard-drive

`ggsave("name.png",device = "png", plot = pl, dpi = "retina", width = 15, height = 25, units = "cm")`



**Optionally, change box colours**
`+ scale_fill_manual( values = c("#fdb462", "#bebada"))`
