# makicoint Package - Quick Start Guide

## Installation Instructions

### Option 1: Install from Tarball (After Building)

1. Open R or RStudio
2. Navigate to the package directory:

```r
# Install the package from source
install.packages("path/to/makicoint_1.0.0.tar.gz", repos = NULL, type = "source")
```

### Option 2: Install with devtools (Development)

```r
# Install devtools if needed
install.packages("devtools")

# Install from local directory
devtools::install("path/to/makicoint")

# Or from GitHub (after uploading)
devtools::install_github("merwanroudane/makicoint")
```

## Building the Package for CRAN Submission

### Prerequisites

Install required packages:

```r
install.packages(c("devtools", "roxygen2", "testthat", "knitr", "rmarkdown"))
```

### Build Steps

1. **Generate Documentation**

```r
setwd("path/to/makicoint")
roxygen2::roxygenize()
```

2. **Run Tests**

```r
devtools::test()
```

3. **Check Package**

```r
devtools::check()
```

4. **Build Package**

```r
devtools::build()
```

This creates: `makicoint_1.0.0.tar.gz`

5. **Final CRAN Check**

```r
devtools::check_built("makicoint_1.0.0.tar.gz")
```

### Platform Testing

```r
# Test on Windows
devtools::check_win_devel()
devtools::check_win_release()

# Test on multiple platforms
devtools::check_rhub()
```

## Quick Test

After installation, test the package:

```r
library(makicoint)

# Generate test data
set.seed(123)
n <- 100
x <- cumsum(rnorm(n))
y <- 0.5 * x + cumsum(rnorm(n))
y[51:100] <- y[51:100] + 2

# Run test
data <- cbind(y, x)
result <- coint_maki(data, m = 1, model = 0)
print(result)
```

Expected output: Test should detect cointegration with a break near observation 50.

## Submitting to CRAN

### Final Checklist

- [ ] `R CMD check` passes with 0 errors, 0 warnings
- [ ] All examples work
- [ ] All tests pass
- [ ] Documentation is complete
- [ ] Version number is correct in DESCRIPTION
- [ ] Email address is valid and monitored
- [ ] NEWS.md is updated
- [ ] README.md is informative

### Submission Process

1. Go to: https://cran.r-project.org/submit.html
2. Upload: `makicoint_1.0.0.tar.gz`
3. Fill in the form:
   - Maintainer: Dr. Merwan Roudane
   - Email: merwanroudane920@gmail.com
4. Check email for verification link
5. Click verification link
6. Wait for CRAN review (typically 1-2 weeks)

### After Submission

- Monitor email: merwanroudane920@gmail.com
- Respond to reviewer comments within 2 weeks
- Be prepared to make quick fixes if requested

## Common Issues and Solutions

### Issue: "Error in roxygen2::roxygenize()"
**Solution:** Install roxygen2: `install.packages("roxygen2")`

### Issue: "Package dependencies not found"
**Solution:** Install MASS: `install.packages("MASS")`

### Issue: "Check fails on examples"
**Solution:** Make sure all example code works and uses set.seed() for reproducibility

### Issue: "Vignette fails to build"
**Solution:** Install knitr and rmarkdown: `install.packages(c("knitr", "rmarkdown"))`

## File Structure

```
makicoint/
├── DESCRIPTION          # Package metadata
├── NAMESPACE           # Exported functions
├── LICENSE             # GPL-3 license
├── README.md           # Package overview
├── NEWS.md             # Version history
├── R/                  # R code files
│   ├── helper_functions.R
│   ├── breaks_1_2.R
│   ├── breaks_3_4_5.R
│   └── main_functions.R
├── man/                # Documentation (generated)
├── tests/              # Unit tests
│   ├── testthat.R
│   └── testthat/
│       └── test-maki.R
├── vignettes/          # Package vignette
│   └── introduction.Rmd
└── .Rbuildignore       # Files to ignore in build
```

## Getting Help

- Package documentation: `?coint_maki`
- Vignette: `vignette("introduction", package = "makicoint")`
- Examples: `example(coint_maki)`
- Email: merwanroudane920@gmail.com

## Next Steps After CRAN Acceptance

1. **Create GitHub Repository**
   - Upload package code
   - Add CI/CD with GitHub Actions
   - Enable issue tracking

2. **Promote Package**
   - Write blog post
   - Share on R-bloggers
   - Present at useR! conference

3. **Maintain Package**
   - Monitor for bugs
   - Respond to user issues
   - Plan future enhancements

---

**Good luck with your package submission to CRAN!**
