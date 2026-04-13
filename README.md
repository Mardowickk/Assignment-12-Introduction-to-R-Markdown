# Assignment-12-Introduction-to-R-Markdown

# Introduction

#R Markdown is a tool that allows you to combine writing, code, and results in the same document. This makes it easier to explain data analysis while also showing the output from the code. When the document is knitted, it creates a report that includes both the text and the results.
```
```{r}
# Narrative Paragraph

#Using R Markdown makes it easier to keep data analysis organized. Instead of having separate files for writing and code, everything is kept together in one document. This helps readers understand the steps used in the analysis. It also makes it easier to update results because the code can be run again at any time.
```

```{r}
# Math Example

#Here is an inline math example: $\alpha + \beta = \gamma$

#Below is a displayed equation:

#$$
#y = \frac{x + 2}{3}
#$$
```

```{r}
library(ggplot2)

data(mtcars)
```

```{r}
summary(mtcars)
```

```{r}
ggplot(mtcars, aes(x = wt, y = mpg)) +
  geom_point() +
  labs(title = "Weight vs MPG",
       x = "Weight",
       y = "Miles Per Gallon")
```

```{r}
# Reflection

#Using R Markdown was a helpful experience because it lets you combine writing and code in the same document. This makes it easier to explain the steps of a data analysis while also showing the results. Compared to writing a plain report, R Markdown keeps everything organized and allows the results to update automatically when the code runs. At first the formatting and code chunks were a little confusing, but after practicing it became easier to understand.
