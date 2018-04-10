## Welcome to the gst-colloquium-workshop-2018 wiki!

# Base function
`getwd()`  - pwd  
`setwd("dir")`  - set your working directory.   
`library("package name")`  - import the package you want to use.   
`head(df)`  - show the first few rows of your data.   
`colnames(df)`  - extract column names.    
`rownames(df)`  - extract row names.    

## Import/Output data
`read.table("file name", header = True)`  - read files into a dataframe.   
`write.table(df, "file name")`  - write your data into a table. 
 
# ggplot function
`aes(x,y,...)`  - Aesthetic mappings   
`geom_line()`  - line plot   
`geom_point()`  - scatter plot   
`geom_bar()`  - bar plot    
`scale_*_continuous(name="", breaks= )`  - set axises    
`scale_color_manual()`  - set discrete color scales     
`scale_fill_gradient(low="",high="")`  - set continuous color scales    
`scale_shape_manual()`  - set shape scales     
       
`ggsave("filename.png")`  - save your plots.     
      
[ggplot cheat sheet](https://www.rstudio.com/wp-content/uploads/2015/03/ggplot2-cheatsheet.pdf)
