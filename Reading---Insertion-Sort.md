Insertion sort is one of a class of simple sorting algorithms. It sorts from the starting point through the finish of a data set/array.  It's general approach follows a few simple steps:

- Each iteration considers only one item or piece of data
- It identifies it's proper location relative to all the other data which has been sorted through already
- Once the location is identified, it inserts at the location
- It continues this process until the entire list has been sorted through

The nature of the sort makes it ideal for building small lists, but due to the fact that the insertion sort must swap/shift values on each iteration, it requires a Big O time space of O(n^2). This makes it okay for sorting short, simple data sets, however the efficiency is very poor if used on larger sets. In addition, it's Big O for space is O(1) since there is one stored entry per iteration. It's a very simple and efficient sort for small data sets, but that is about the limit of its usage.