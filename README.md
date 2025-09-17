
<!-- README.md is generated from README.Rmd. Please edit that file -->

# tests.as.linear

<!-- badges: start -->
<!-- badges: end -->

The goal of tests.as.linear is to create a companion visualization
package for Jonas Kristoffer Lindeløv’s [tests as
linear](https://lindeloev.github.io/tests-as-linear/#1_the_simplicity_underlying_common_tests)
discussion.

In 2019, Jonas Kristoffer Lindeløv won over the world with this ‘Tests
as Linear’ discussion, describing how many statistical tests share
foundations. These common foundations mean that a simple linear model
can help us understand the logic of many tests.

Dr. Lindeløv used ggplot2 to visually illustrate these insights, but did
not venture into extension to make the viz code more digestible. We
believe that with some ggplot2 extension and a bit of function wrapping,
the visualization code itself can serve as a companion narrative to
further illuminate the elegance exposed in Dr. Lindeløv’s compelling
‘tests as linear’ guide.

# scatter_data

``` r
D_correlation = data.frame(MASS::mvrnorm(30, mu = c(0.9, 0.9), Sigma = matrix(c(1, 0.8, 1, 0.8), ncol = 2), empirical = TRUE))  # Correlated data


scatter_data = D_correlation |> 
  dplyr::mutate(x = X1*0.5+0.2,
         y = X2*0.5+0.4)
```

### `geom_lm()` proposal

<details>

### 1.

``` r
library(ggplot2)

StatSmoothLm <- ggproto("StatSmoothLm", StatSmooth,
                        default_aes = aes(color = after_stat("beta_1")))


geom_lm <- make_constructor(GeomSmooth, stat = StatSmoothLm, method = lm, se = FALSE)
```

</details>

``` r
ggplot(scatter_data) + 
  aes(x, y) + 
  geom_point() +
  geom_lm()
#> `geom_smooth()` using formula = 'y ~ x'
```

![](README_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

### `geom_lm_intercept()` proposal

<details>

``` r
GeomLmIntercept <- ggproto("GeomLmIntercept", 
                           GeomHline, 
                           default_aes = GeomHline$default_aes |> 
                             modifyList(GeomSmooth$default_aes[c("colour", "linewidth")])
                           )


compute_group_lm_intercept <- function(data, scales){
  data
  
  fit = lm(I(y) ~ I(x), data)
  data.frame(yintercept = coefficients(fit)[1][[1]])
  
}

StatLmIntecept <- ggproto("StatLmIntecept", 
                          Stat, 
                          compute_group = 
                            compute_group_lm_intercept,
                          required_aes = c("x", "y"),
                          dropped_aes = c("x", "y"),
                          default_aes = aes(color = after_stat("beta_0"))
                      )


geom_lm_intercept <- make_constructor(GeomLmIntercept, stat = StatLmIntecept)
```

</details>

``` r
last_plot() + 
  geom_lm_intercept()
#> `geom_smooth()` using formula = 'y ~ x'
```

![](README_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

### `scale_color_tal()` proposal (tal = tests as linear)

<details>

``` r

scale_color_tal <- function(...){
  
  scale_color_discrete(name= NULL, 
                     # values=c("blue", "red"), w/ manual - 
                     labels = c(beta_0 = bquote(beta[0]*" (intercept)"), 
                                beta_1 = bquote(beta[1]*" (slope)")), ... )
  
}
```

</details>

``` r
last_plot() +
  scale_color_tal()
#> `geom_smooth()` using formula = 'y ~ x'
```

![](README_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

### `theme_tal()` proposal (tal = tests as linear) and `tal_defaults()` (which just wraps theme_tal and scale_color_tal)

<details>

``` r
theme_tal <- function(...){
  
  theme_light(base_size = 17, paper = "white", ...) +
    theme(legend.position = c(.2, .9),
          legend.background = element_rect(fill = "white"))
}


tal_defaults <- function(...){

list(theme_tal(),
     scale_color_tal()#,
     # labs(color = NULL)
    )

}
```

</details>

``` r
last_plot() + 
  theme_tal()
#> `geom_smooth()` using formula = 'y ~ x'
```

![](README_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->

# `stamp_axes()` proposal

<details>

``` r
# tests as linear layer
stamp_axes = function(){

    list(
    geom_hline(yintercept = 0, linetype = "dashed", color = "gray"),
    geom_vline(xintercept = 0, linetype = "dashed", color = "gray")
    )

}
```

</details>

``` r
last_plot() + 
  stamp_axes() + 
  coord_equal()
#> `geom_smooth()` using formula = 'y ~ x'
```

![](README_files/figure-gfm/unnamed-chunk-12-1.png)<!-- -->

------------------------------------------------------------------------

# put it all together for Pearson correlation discussion

``` r
ggplot(scatter_data) + 
  aes(x, y) + 
  geom_point() +
  geom_lm() + 
  geom_lm_intercept() + 
  tal_defaults() + 
  stamp_axes() + 
  coord_equal()
#> `geom_smooth()` using formula = 'y ~ x'
```

![](README_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

# Spearman, almost for free!

``` r
last_plot() + 
  aes(x = rank(x),
      y = rank(y)) 
#> `geom_smooth()` using formula = 'y ~ x'
```

![](README_files/figure-gfm/unnamed-chunk-14-1.png)<!-- -->

### T test

#### Data

``` r
rnorm_fixed = function(N, mu = 0, sd = 1) scale(rnorm(N)) * sd + mu

# T-test
D_t1 = data.frame(y = rnorm_fixed(20, 0.5, 0.6),
                  x = runif(20, 0.93, 1.07))  # Fix mean and SD
```

### `geom_v_spread()` proposal

<details>

``` r
compute_group_vspread <- function(data, scales){
  
  data |>
    dplyr::mutate(x = 0)
  
}

StatVSpread <- ggproto("StatVSpread", 
                       Stat, 
                       compute_group = compute_group_vspread,
                       default_aes = aes(label = after_stat(y) |> round(2)))

geom_v_spread <- make_constructor(GeomPoint, stat = StatVSpread)


GeomLabelJust <- ggproto("GeomLabelJust", GeomLabel,
                         default_aes = GeomLabel$default_aes |>
                           modifyList(aes(hjust = 0, 
                                          linewidth = 0,
                                          fill = NA, 
                                          size = from_theme(pointsize*2),
                                          color = "grey")))

geom_v_spread_label <- make_constructor(GeomLabelJust, stat = StatVSpread)
```

</details>

``` r
ggplot(D_t1) +
  aes(y = y) + 
  geom_v_spread() + 
  geom_v_spread_label() +
  tal_defaults()  # theme and scale_colors
```

![](README_files/figure-gfm/unnamed-chunk-17-1.png)<!-- -->

### `geom_v_mean()` and `stamp_v_mean_null()` proposal

<details>

``` r

compute_group_vmean <- function(data, scales){
  
  data$x <- data$x %||% 0
  
  data |>
    dplyr::summarise(y = mean(y),
                     x = mean(x)) 
  
}

StatVMean <- ggproto("StatVMean", Stat, 
                       compute_group = compute_group_vmean,
                     default_aes = aes(color = after_stat("beta_0")))

GeomPointLine <- ggproto("GeomPointLine", GeomPoint,
                         default_aes = GeomPoint$default_aes |> 
                           modifyList(aes(shape = "-")) |>
                           modifyList(aes(size = from_theme(pointsize*12))))


geom_v_mean <- make_constructor(GeomPointLine, stat = StatVMean)


stamp_v_mean_null <- function(x = 0, y = 0, color = "grey"){
    
  annotate(GeomPointLine, x = x, y = y, color = color)

}
```

</details>

``` r
last_plot() +
  geom_v_mean() +
  stamp_v_mean_null()
```

![](README_files/figure-gfm/unnamed-chunk-19-1.png)<!-- -->

### put it all together for t-test discussion…

``` r
ggplot(D_t1) +
  aes(y = y) + 
  geom_v_spread() + 
  geom_v_spread_label() +
  tal_defaults() +
  geom_v_mean() +
  stamp_v_mean_null()
```

![](README_files/figure-gfm/unnamed-chunk-20-1.png)<!-- -->

# wilcoxon, almost for free

``` r
signed_rank = function(x) sign(x) * rank(abs(x))

last_plot() + 
  aes(y = signed_rank(y))
```

![](README_files/figure-gfm/unnamed-chunk-21-1.png)<!-- -->
