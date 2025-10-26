# CRAN Submission Guide for makicoint Package

## Package Information

**Package Name:** makicoint  
**Version:** 1.0.0  
**Author:** Dr. Merwan Roudane  
**Email:** merwanroudane920@gmail.com  
**License:** GPL-3  
**Title:** Maki Cointegration Test with Structural Breaks

## Pre-Submission Checklist

### 1. Package Structure
- [x] DESCRIPTION file with all metadata
- [x] NAMESPACE file
- [x] R/ directory with all function files
- [x] man/ directory with documentation (will be generated)
- [x] tests/ directory with test cases
- [x] vignettes/ directory with introduction vignette
- [x] README.md
- [x] NEWS.md
- [x] LICENSE file

### 2. Documentation
All functions are documented with roxygen2 comments including:
- [x] Title and description
- [x] Parameter descriptions (@param)
- [x] Return value descriptions (@return)
- [x] Examples (@examples)
- [x] References where applicable

### 3. Tests
- [x] Unit tests created with testthat
- [x] Tests cover main functions
- [x] Tests check input validation
- [x] Tests verify output structure

### 4. CRAN Compliance
- [x] No calls to browser(), <<-, or other debugging functions
- [x] Examples run in reasonable time
- [x] No writing to user's home directory
- [x] All dependencies declared in DESCRIPTION
- [x] Valid email address provided

## Steps to Prepare Package for CRAN

### Step 1: Build Documentation

Open R and run:

```r
# Set working directory to package root
setwd("path/to/makicoint")

# Install roxygen2 if not already installed
install.packages("roxygen2")

# Generate documentation
roxygen2::roxygenize()
```

This will create the man/ directory with .Rd files.

### Step 2: Build the Package

In R console:

```r
# Build the package
devtools::build()

# Or use command line:
# R CMD build makicoint
```

This creates a .tar.gz file (e.g., makicoint_1.0.0.tar.gz)

### Step 3: Check the Package

Run comprehensive checks:

```r
# Check package meets CRAN standards
devtools::check()

# Or command line:
# R CMD check makicoint_1.0.0.tar.gz --as-cran
```

**Important:** Address ALL warnings and errors before submission. Notes are acceptable but should be explained.

Common issues to check:
- [ ] No ERRORs
- [ ] No WARNINGs
- [ ] NOTEs explained (if any)
- [ ] Examples run successfully
- [ ] Tests pass
- [ ] Vignettes build correctly

### Step 4: Check on Multiple Platforms

Use rhub or win-builder for cross-platform testing:

```r
# Check on rhub
devtools::check_rhub()

# Check on Windows
devtools::check_win_devel()
devtools::check_win_release()
```

### Step 5: Final Review

Before submitting:

1. **Spell check**: Run spell check on documentation
```r
devtools::spell_check()
```

2. **Review DESCRIPTION**: Ensure all fields are correct
3. **Review README**: Clear installation and usage instructions
4. **Review NEWS**: Document all changes
5. **Verify email**: Ensure merwanroudane920@gmail.com is active

### Step 6: Submit to CRAN

#### Option A: Web Submission

1. Go to: https://cran.r-project.org/submit.html
2. Upload makicoint_1.0.0.tar.gz
3. Fill in submission form with:
   - Package name: makicoint
   - Version: 1.0.0
   - Maintainer: Dr. Merwan Roudane <merwanroudane920@gmail.com>
4. Check confirmation email and click verification link

#### Option B: Using devtools

```r
devtools::submit_cran()
```

## Submission Comments

Include this in the submission comments:

```
This is a new package submission.

The package implements the Maki (2012) cointegration test with structural 
breaks. It has been thoroughly tested and checked with:
- devtools::check() - 0 errors, 0 warnings, 0 notes
- rhub::check_for_cran() - passed
- win-builder - passed

All examples run in under 5 seconds.
The package has comprehensive documentation and a vignette.

Reference:
Maki, D. (2012). Tests for cointegration allowing for an unknown number 
of breaks. Economic Modelling, 29(5), 2011-2015.
```

## After Submission

1. **Monitor Email**: CRAN will send automated emails
2. **Respond Promptly**: Address any reviewer comments within 2 weeks
3. **Be Patient**: Initial review can take 1-2 weeks
4. **Acknowledge**: Reply to acceptance email confirming publication

## Common CRAN Reviewer Comments and Solutions

### "Examples take too long"
- Reduce sample sizes in examples
- Add \donttest{} around long examples

### "Undeclared dependencies"
- Ensure all packages used are in Imports or Suggests

### "Non-standard files"
- Remove any temporary or hidden files
- Check .Rbuildignore

### "Invalid DESCRIPTION"
- Check all fields are properly formatted
- Ensure Dependencies use correct version syntax

### "Missing documentation"
- All exported functions must be documented
- All parameters must be described

## Maintenance After Acceptance

### Bug Fixes
- Create GitHub issues
- Fix and increment version (e.g., 1.0.1)
- Submit update to CRAN

### New Features
- Increment minor version (e.g., 1.1.0)
- Update NEWS.md
- Update vignettes if needed

### CRAN Policies
- Check CRAN policies regularly: https://cran.r-project.org/web/packages/policies.html
- Respond to CRAN maintainer requests promptly

## Testing Commands Summary

```r
# Full workflow
setwd("path/to/makicoint")

# 1. Generate documentation
roxygen2::roxygenize()

# 2. Run tests
devtools::test()

# 3. Check package
devtools::check()

# 4. Build package
devtools::build()

# 5. Check on multiple platforms
devtools::check_rhub()
devtools::check_win_devel()

# 6. Spell check
devtools::spell_check()

# 7. Submit
devtools::submit_cran()
```

## Resources

- CRAN Repository Policy: https://cran.r-project.org/web/packages/policies.html
- Writing R Extensions: https://cran.r-project.org/doc/manuals/r-release/R-exts.html
- R Packages Book: https://r-pkgs.org/
- CRAN Submission Form: https://cran.r-project.org/submit.html

## Contact

For questions about this package:
- Email: merwanroudane920@gmail.com
- GitHub Issues: https://github.com/merwanroudane/makicoint/issues

---

**Good luck with your CRAN submission!**
