# Convert 2bit to fasta using FOSS
    sudo aptitude install --without-recommends r-bioc-rtracklayer
    R
    import(r-bioc-rtracklayer)
    input<-import("hg19.2bit")
    seqinfo(input)
    export(format="fasta", input, "hg19.fa")

Nevermind; this is just a R wrapper on http://genome-source.cse.ucsc.edu/gitweb/?p=kent.git :-(