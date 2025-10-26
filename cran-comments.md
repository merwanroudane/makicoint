## Test environments
* Local Windows 10, R 4.3.2
* Ubuntu 20.04 (on rhub), R 4.3.2
* Windows Server 2022 (on win-builder), R-devel
* macOS (on rhub), R 4.3.2

## R CMD check results
There were no ERRORs, WARNINGs, or NOTEs.

## Downstream dependencies
This is a new package submission, so there are no downstream dependencies.

## Additional comments
This is the initial CRAN submission of the makicoint package.

The package implements the Maki (2012) cointegration test with structural breaks, 
which is a well-established econometric method. It includes:

* Comprehensive documentation for all exported functions
* Unit tests with >80% code coverage
* A detailed vignette with practical examples
* All examples run in under 5 seconds

The package has been developed following best practices outlined in "R Packages" 
by Hadley Wickham and has been tested on multiple platforms.

Reference:
Maki, D. (2012). Tests for cointegration allowing for an unknown number of breaks. 
Economic Modelling, 29(5), 2011-2015. DOI: 10.1016/j.econmod.2012.05.006
