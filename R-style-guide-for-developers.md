We follow Google's R style guide (https://web.stanford.edu/class/cs109l/unrestricted/resources/google-style.html) with the exception that we name nothing using CamelCase nor snail.case but always use snake_case.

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


