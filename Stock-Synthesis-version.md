The current version of ss3sim is coded to work with the most recent version of Stock Synthesis. Should you want to roll back to a previous version of Stock Synthesis the following code can be used to align your version

## 3.24
```
devtools::install_github("r4ss/r4ss@2622cfe")
devtools::install_github("ss3sim/ss3sim@59cc5aa")
```

## 3.30.14
```
install.packages("r4ss")
install.packages("ss3sim")
```

## Current
```
devtools::install_github("r4ss/r4ss", ref = "development")
devtools::install_github("ss3sim/ss3sim", ref = "development")
```