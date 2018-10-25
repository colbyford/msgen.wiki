## Load in your libraries
```r
library(msgen)
library(AzureSMR)
```

## Read in your FASTA/BAM files from your local machine
```r
```

## Get connected to your Azure subscription
```r
sc <- createAzureContext(tenantID = "{TID}", clientID = "{CID}", authKey= "{KEY}")
```

## Write your files to blob storage
```r
azurePutBlob(sc, storageAccount = "mygenomicsstorage", container = "fastafiles", 
             contents = fastafile1,
             blob = fastafile1) 
```