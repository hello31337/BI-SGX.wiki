Qliphoth provides built-in functions for GWAS using VCF format data uploaded from data owner.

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