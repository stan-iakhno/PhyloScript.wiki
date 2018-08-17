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

### Subset by day, organ, diet. In this example the baseline is culled with yeast Ileum day 14 being calculated

`diver.2gr <- diver[diver$diet != "baseline",]`

`diver.2gr.d7 <- diver.2gr[diver.2gr$day == "14",]`

`diver.2gr.d7.col <- diver.2gr.d7[diver.2gr.d7$organ == "IL",]`

`diver.2gr.d7.col.yeast <- diver.2gr.d7.col[diver.2gr.d7.col$diet == "yeast",]`

### Calculate central tendency, median with IQR 

`median(diver.2gr.d7.col.yeast$Shannon)`

`IQR(diver.2gr.d7.col.yeast$Shannon)`

`median(diver.2gr.d7.col.yeast$Simpson)`

`IQR(diver.2gr.d7.col.yeast$Simpson)`

`median(diver.2gr.d7.col.yeast$Observed)`

`IQR(diver.2gr.d7.col.yeast$Observed)`