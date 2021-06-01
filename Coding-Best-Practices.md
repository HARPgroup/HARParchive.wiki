- **Create functions for commonly re-used code**
  - store code in known paths so that we can easily include it in other functions.
  - Package/Functionalize - it's about time. Add basic package plumbing to om repo?
- **Separate data Retrieval, Analysis, and Visualization** 
  - functions that have combined code for these 3 operations are difficult to modularize and expand/build-upon.
  - Most important to separate data retrieval first.  Data sets should be passed in to analysis and visualization functions under all circumstances.
- **Never, ever, ever use `implicit` global variables in a function no matter what you are faced with!!**
- **Return Graphic objects as variables:** When using ggplot (and maybe plot?), a graph should be stored in a variable, then rendered in a separate line, examples:
  - slow but fancy:
```
# Create a variable with a plot in it, this will NOT display immediately
myDiamonds <- ggplot(diamonds, aes(x=carat, y=price)) + geom_point(aes(color=cut))
# Show the plot
myDiamonds
# Add a loess type curve to the plot
myDiamonds + geom_smooth()
```
  - Fast and basic -- save any plot at any time: 
```
# create the plot and stash in plot1
plot1 <- ggplot(mtcars, aes(x=cyl)) + geom_bar()
  # saves the last plot.  
ggsave("myggplot.png")  
# Save a specific plot in any variable
ggsave("myggplot.png", plot=plot1)
```
- **Save() operations should also be separate from other functions.**  When we retrieve data, analyze it, and visualize in separate functions, we should also save them in separate functions if at all possible.