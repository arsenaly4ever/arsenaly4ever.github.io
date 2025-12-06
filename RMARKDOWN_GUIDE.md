# RMarkdown Guide for GitHub Pages

This guide will help you create blog posts using RMarkdown for your Jekyll-based GitHub Pages site.

## Prerequisites

1. **R**: Download and install from [CRAN](https://cran.r-project.org/)
2. **RStudio**: Download from [RStudio](https://www.rstudio.com/products/rstudio/download/) (recommended but not required)
3. **Required R Packages**:
   ```R
   install.packages(c("rmarkdown", "knitr"))
   ```

## Quick Start

### 1. Create a New Post

Copy the template file to the `_posts` directory with the proper naming convention:

```bash
cp rmarkdown-template.Rmd _posts/YYYY-MM-DD-your-post-title.Rmd
```

**Important**: Jekyll requires posts to follow the naming convention `YYYY-MM-DD-title.Rmd`

### 2. Edit the YAML Front Matter

Update the header of your .Rmd file:

```yaml
---
layout: post
title: "Your Post Title"
excerpt: "A brief description"
modified: 2025-12-06, 09:00:00
tags: [tag1, tag2, tag3]
comments: true
category: blog
output:
  md_document:
    variant: gfm
    preserve_yaml: true
---
```

### 3. Write Your Content

Use standard RMarkdown syntax:

- Markdown for text formatting
- R code chunks for analysis and visualization
- Inline R code for dynamic values
- LaTeX for mathematical equations

### 4. Knit to Markdown

In RStudio:
- Click the "Knit" button, or
- Run: `rmarkdown::render("_posts/YYYY-MM-DD-your-post-title.Rmd")`

In R console:
```R
rmarkdown::render("_posts/YYYY-MM-DD-your-post-title.Rmd",
                  output_format = "md_document",
                  output_options = list(variant = "gfm", preserve_yaml = TRUE))
```

This will create a `.md` file in the same directory.

### 5. Commit and Push

```bash
git add _posts/YYYY-MM-DD-your-post-title.Rmd
git add _posts/YYYY-MM-DD-your-post-title.md
git commit -m "Add new blog post"
git push
```

## Tips and Best Practices

### Figure Management

RMarkdown will create a directory for figures (e.g., `YYYY-MM-DD-title_files/`). These are automatically handled if you set up the output correctly.

Set chunk options for consistent figure sizing:

```r
knitr::opts_chunk$set(
  fig.width = 8,
  fig.height = 6,
  fig.path = "figures/",
  fig.align = 'center'
)
```

### Code Chunk Options

Common chunk options:

- `echo = FALSE`: Hide code, show results
- `eval = FALSE`: Show code, don't run it
- `include = FALSE`: Run code, hide everything
- `message = FALSE`: Hide messages
- `warning = FALSE`: Hide warnings
- `fig.cap = "Caption"`: Add figure caption

Example:
```{r example, echo=FALSE, fig.cap="My Plot"}
plot(1:10)
```

### Using Packages

Load packages in a setup chunk at the beginning:

```{r setup, include=FALSE}
knitr::opts_chunk$set(echo = TRUE)
library(ggplot2)
library(dplyr)
library(knitr)
```

### Tables

For nice tables, use `knitr::kable()`:

```{r}
knitr::kable(head(mtcars), caption = "Motor Trend Cars")
```

### Inline Code

Embed R results in text:

```markdown
The mean is `r mean(x)` and the median is `r median(x)`.
```

### Math Equations

Use LaTeX syntax:

- Inline: `$E = mc^2$`
- Display: `$$\int_0^\infty e^{-x^2} dx$$`

## Troubleshooting

### Issue: YAML not preserved

Make sure your output settings include `preserve_yaml: true`:

```yaml
output:
  md_document:
    variant: gfm
    preserve_yaml: true
```

### Issue: Figures not showing

Check that:
1. Figure files are committed to git
2. Figure paths are correct (relative paths)
3. The `_posts/*_files/` directory is committed

### Issue: Code not rendering

Verify that:
1. Code chunks have proper syntax: ` ```{r} `
2. There are no syntax errors in your R code
3. Required packages are installed

## Example Workflow

1. **Start a new post**:
   ```bash
   cp rmarkdown-template.Rmd _posts/2025-12-06-my-analysis.Rmd
   ```

2. **Edit in RStudio**:
   - Update YAML front matter
   - Write content with R code
   - Preview by knitting

3. **Generate markdown**:
   - Click "Knit" in RStudio
   - Check the generated .md file

4. **Test locally** (optional):
   ```bash
   bundle exec jekyll serve
   ```
   View at http://localhost:4000

5. **Publish**:
   ```bash
   git add _posts/2025-12-06-my-analysis.*
   git commit -m "Add my analysis post"
   git push
   ```

## Resources

- [RMarkdown Documentation](https://rmarkdown.rstudio.com/)
- [RMarkdown Cheatsheet](https://www.rstudio.com/wp-content/uploads/2015/02/rmarkdown-cheatsheet.pdf)
- [Knitr Options](https://yihui.org/knitr/options/)
- [Jekyll Documentation](https://jekyllrb.com/docs/)

## Files in This Repository

- `rmarkdown-template.Rmd`: Template file with examples
- `_posts/2025-12-06-rmarkdown-example.Rmd`: Complete example post
- `RMARKDOWN_GUIDE.md`: This guide

## Color Scheme

Your site uses:
- Highlight color: `#CC0000` (red)
- Lowlight color: `#000000` (black)

Use these in your plots for consistency:

```r
plot(x, y, col = "#CC0000")
```

Happy blogging with RMarkdown! 🎉
