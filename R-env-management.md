## Ubuntu setup

### Upgrading R

- https://genomespot.blogspot.com/2020/06/installing-r-40-on-ubuntu-1804.html

### Reinstall Rstudio Server

Uninstall Rstudio-server:

```bash
sudo apt-get remove --purge rstudio-server
```

Install Rstudio-server:
- https://www.rstudio.com/products/rstudio/download-server/debian-ubuntu/

Delete user settings
- https://support.rstudio.com/hc/en-us/articles/218730228-Resetting-a-user-s-state-on-RStudio-Server


#.libPaths("/home/sean/R/x86_64-pc-linux-gnu-library/4.1")

```r
if (Sys.info()[["nodename"]] == "rstudio-cb2") {
  # 20.04
  cran_repo <- "https://packagemanager.rstudio.com/all/__linux__/focal/latest"
} else {
  cran_repo <- "https://packagemanager.rstudio.com/all/__linux__/bionic/latest"
}

options(repos = c(
  CALICO = "XXXXXX",
  CRAN = cran_repo
))  

```
