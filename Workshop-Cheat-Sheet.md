## Welcome to the gst-colloquium-workshop-2018 wiki!

# Base function
* `getwd()`  - pwd  
* `setwd("dir")`  - set your working directory.   
* `library("package name")`  - import the package you want to use.   
* `head(df)`  - show the first few rows of your data.   
* `colnames(df)`  - extract column names.    
* `rownames(df)`  - extract row names.    

## Import/Output data
* `read.table("file name", header = True)`  - read files into a dataframe.   
* `write.table(df, "file name")`  - write your data into a table. 

## Data frame manipulation (use built-in data `mtcars` as an example)
* `head(mtcars)`: get the first few rows of mtcars.
* `mtcars[1:4, ]`: get rows from 1 to 4 and all columns.
* `mtcars[, 2:6]`: get all rows and columns from 2 to 6.
* `mtcars[1:5, 2:6]`: get rows from 1 to 5 and columns from 2 to 6.
* `mtcars$mpg`: get the `mpg` column.

# ggplot function
* `aes(x,y,...)`  - Aesthetic mappings   
* `geom_line()`  - line plot   
* `geom_point()`  - scatter plot   
* `geom_bar()`  - bar plot    
* `scale_*_continuous(name="", breaks= )`  - set axises    
* `scale_color_manual()`  - set discrete color scales     
* `scale_fill_gradient(low="",high="")`  - set continuous color scales    
* `scale_shape_manual()`  - set shape scales     
       
* `ggsave("filename.png")`  - save your plots.     
      
* [ggplot cheat sheet](https://www.rstudio.com/wp-content/uploads/2015/03/ggplot2-cheatsheet.pdf)
