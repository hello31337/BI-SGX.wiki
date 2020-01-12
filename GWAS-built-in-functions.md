Qliphoth provides built-in functions for GWAS using VCF format data uploaded from data owner.

## List of GWAS built-in functions
* [inquiryVCF](#inquiryVCF)
* [searchAnnotation](#searchAnnotation)
* [alleleFreq](#alleleFreq)
* [fisherExactTest](#fisherExactTest)
* [logisticRegression](#logisticRegression)
* [PCA](#PCA)

## inquiryVCF
Obtain list of filenames of available VCF files which match designated conditions (chromosome number, population and disease) by arguments. Note that conditions are arbitrarily registered by data owners when they upload their VCF files. The list is output to result message directly.

### arguments
* `string`: Chromosome number.
* `string`: Population. For more info, see [this website](https://www.internationalgenome.org/category/population/). 
* `string`: Disease type.

If you pass empty string for argument, it means that you don't designate any condition in that context. For example, if you pass empty string `""` in the first argument, all of chromosome numbers will be regarded as the ones which should be searched.
Inquired filename list is written in output file.

### return value
* `int`: Exit status. `0` means success, `-1` means error.

### example
```
status = searchAnnotation("21", "JPT", "")

if status != 0
   println "Error has occurred while inquiring available VCF list." 
end
```
<br><br>

## searchAnnotation
Search annotation whose reference ID (like `rsXXXXXXXXX`) is equal to the given argument from local database. You have to prepare database of VCF format data.

### arguments
* `string`: Reference ID.
* `int`: Display mode. `0` or `1` can be used. `0` is for raw VCF format, `1` is for listed format.
* `int`: Whether include information about diseases from Clinvar DB table, if exists.

### return value
* `int`: Exit status. `0` means success, `-1` means error.
  
Inquired annotation is written in output file.

### example
```
status = searchAnnotation("rs1337534909", 1, 1)

if status != 0
   println "Error has occurred while searching annotation." 
end
```

## alleleFreq


## fisherExactTest


## logisticRegression


## PCA