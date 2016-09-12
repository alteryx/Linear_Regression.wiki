```r
library(magrittr)
mod <- lm(mpg ~ ., data = mtcars)
summary(mod) %>%
  coef %>%
  format(digits = 4, trim = TRUE) %>%
  cbind(rownames(.), .) %>%
  apply(1, paste0, collapse = "|") %>%
  data.frame(grp = 'Coef_Est', out = ., stringsAsFactors = FALSE)
```