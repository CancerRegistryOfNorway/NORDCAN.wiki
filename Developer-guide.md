# R package guidelines

R package development can follow guidelines presented in https://r-pkgs.org/ unless otherwise specified in this document.

## nordcancore

- all metadata concerning all nordcan (input) datasets such as `cancer_record_dataset` and their columns
- general utilities not specific to some usage (not specific e.g. to computing statistics)

## nordcanpreprocessing

- applies metadata and utilities from **nordcancore** to verify and enrich nordcan (input) datasets such as `cancer_record_dataset`
- contains solutions specific to preprocessing, and not e.g. statistics computation
- verification functions may be used in other packages that this package does not depend on

## nordcansurvival

- functions specific to survival statistics computation only
- may depend on other nordcan packages above but does not necessarily need to

## nordcanepistats

- applies metadata and utilities from above nordcan packages to compute statistics
- functions specific to statistics computation

# Documentation guidelines

- all requirements must be documented (this is done primarily where datasets supplied by the user are described)
- all objects, functions, commands, etc. made available to the user must be documented
  + e.g. internal R package functions do not need to be documented, but can be if there's a special need for it; exported functions should be documented using the R-specific documentation system
- all non-obvious statistical methods should be documented (or have a reference)
  + e.g. instead of explaining how relative survival is computed just refer to publication where the method is presented
  + e.g. simply counting rows does not really need explaining, whereas counting prevalent cases is more complicated and does need to be explained
- because statistical methods need to be explained, also new datasets and columns formed based on the user-supplied datasets must be documented
  + e.g. how the various exclusion rules in preprocessing were defined in code must be documented
  + however, naturally any temporary, only internally used, short-term columns / datasets / other objects do not need to be documented

# General code style guidelines

We name nothing using CamelCase nor snail.case. Instead everything should be named using snake_case.

Good: my_var, my_fun

Bad: myvar, myfun, MyVar, MyFun, myVar, myFun, My_Var, My_Fun, etc.

# R style guidelines

We follow Google's R style guide (https://web.stanford.edu/class/cs109l/unrestricted/resources/google-style.html) with the exception that we name nothing using CamelCase nor snail.case but always use snake_case.

## General

### Object names

Good: my_var, my_fun

Bad: myvar, myfun, MyVar, MyFun, myVar, myFun, My_Var, My_Fun, etc.

### Object element names

Good: 
```R
my_list <- list(my_elem_1 = something, my_elem_2 = something_else)
```

Bad: 
```R
my_list <- list(MyElem1 = something, MyElem2 = something_else)
my_list <- list(Elem1 = something, Elem2 = something_else)
my_list <- list(My_Elem1 = something, My_Elem2 = something_else)
```

### Assignment

Let's avoid `=` for assignment. If `<-` is used consistently for assignment
then assignments are easy to identify in code (and easy to separate from
e.g. usage of function arguments such as `my_fun(arg = obj)`).

Good:
```R
my_var <- 1
```
Bad:
```R
my_var = 1
```

### If-else

Be mindful of appropriate spacing and write if-else conditions on multiple lines.

Good:
```R
if (a == 1) {
  my_var <- "something"
} else {
  my_var <- "something else"
}
```

Bad:
```R
if (a == 1) {my_var = "something"} else {my_var = "something else"}
```
```R
if(a == 1){
my_var = "something"
}else{
my_var = "something else"
}
```

## Functions

Refer to functions from other packages explicitly using `pkg::fun` instead of just `fun`.
There are exceptions. You don't need to do that with e.g. data.table's `:=`, although
it is actually a function.

Good:
```R
my_fun <- function(x) {
  # ... some code ...
  dt <- data.table::data.table(a = something, b = something_else)
  dt[, "c" := something_else_again]
  # ... some code ...
  something <- basicepistats::stat_count(x)
  # ... some code ...
  return(result)
}
```

Bad:
```R
my_fun <- function(x) {
  # ... some code ...
  dt <- data.table(a = something, b = something_else)
  dt[, "c" := something_else_again]
  # ... some code ...
  something <- stat_count(x)
  # ... some code ...
  return(result)
}
```

## Specific to using data.tables

### Assignment

data.table has a different syntax for assignment to columns.
Actually using the data.frame syntax for assignment can 
cause problems (raise warnings)!

Good:
```R
dt[, "my_col" := my_values]
dt[my_other_col == 1, "my_col" := conditional_value]
```

Bad:
```R
dt[, "my_col"] <- my_values
dt[["my_col"]] <- my_values
dt$my_col <- my_values
dt$my_col[dt$my_other_col == 1] <- conditional_value
```
### When function output is a data.table

data.table has a quirk where a data.table output by a function should
be returned as `dt[]` instead of `dt` to ensure printing will work.
The object is returned correctly in either case, only the printing
will not work immediately when output by a function using just `dt`.

Good:
```R
my_fun <- function(x) {
  # .. some code
  return(dt[])
}
```

Bad:
```R
my_fun <- function(x) {
  # .. some code
  return(dt)
}
```


