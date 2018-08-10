`library(dada2); `

`packageVersion("dada2")`

`getwd()`

`setwd(dir = "/home/stanislav/Seqs/FoN011/all_s")`

`library(dada2); packageVersion("dada2")`

# Filename parsing

`path <- "run_6014/fw" # CHANGE ME to the directory containing your demultiplexed fastq files`

`filtpath <- file.path(path, "filtered") # Filtered files go into the filtered/ subdirectory`

`fns <- list.files(path, pattern="fastq") # Change if different file extensions`

# Filtering and hacking primer sequence off

`out<-filterAndTrim(fwd=file.path(path, fns), filt=file.path(filtpath, fns),`

                   `maxN=0, maxEE=5, truncQ=2, trimLeft = 20, rm.phix=TRUE,`

                   `compress=TRUE, multithread=TRUE)`

`library(dada2); packageVersion("dada2")`

# File parsing

`filtpath <- "run_6014/fw/filtered" # Change to the directory containing your filtered fastq files`

`filts <- list.files(filtpath, pattern="fastq", full.names=TRUE) # CHANGE if different file extensions`

`sample.names <- sapply(strsplit(basename(filts), "_lib"), `[`, 1) # Takes advantage of Illumina-produced sequence names`

`names(filts) <- sample.names`

### Learn error rates

`set.seed(100)`

`err <- learnErrors(filts, nbases = 1e8, multithread=TRUE, randomize=TRUE)`

### Infer sequence variants

`dds <- vector("list", length(sample.names))`

`names(dds) <- sample.names`

`for(sam in sample.names) {`

  `cat("Processing:", sam, "\n")`

  `derep <- derepFastq(filts[[sam]])`

  `dds[[sam]] <- dada(derep, err=err, multithread=TRUE)`

`}`

# Construct sequence table and write to disk

`seqtab <- makeSequenceTable(dds)`

`saveRDS(seqtab, "seqtab.fw.6014.rds")`

###Chimera removal

`seqtab.nochim.fw <- removeBimeraDenovo(seqtab, method="consensus", multithread=TRUE, verbose=TRUE)`

###Save chimera-free ASV table

`saveRDS(seqtab.nochim.fw, "seqtab.nochim.fw.6014.rds")`

###Save the error model

`saveRDS(err, file = "err.6014.rds")`

###Read survival check-up

`getN <- function(x) sum(getUniques(x))`

`track <- cbind(out,sapply(dds, getN), rowSums(seqtab.nochim.fw))`

`colnames(track) <- c( "merged", "nonchim")`

`rownames(track) <- sample.names`

`track`

###Save the log

`saveRDS(track, file = "track.fw.6014.rds")`
