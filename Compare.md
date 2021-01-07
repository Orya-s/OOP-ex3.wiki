# Comparing the implementation of a directed weighted graph in Python VS Java

### We compared the implementation of our algorithms in this repository with the implementation in OOP-ex2 repository and the implementation in Python's NetworkX library.

The functions we compared are:
- shortest_path(id1, id2)
- connected_component(id1)
- connected_components()

We made the comparison on 4 different graphs, which we generated randomly and saved as json files, according to the size that was requested in the instructions in the course's github (100, 10^4, 10^5, 10^6). <br /> (We made this comparisons before the instructions were updated that it needs to be done on the json files that were added to the Moodle. We got an approval that this is okay). <br /> 
Notice: The load function from NetworkX did not work on the json files from the data package that was provided, so the load was 
done with our Python code. The function "connected component" does not exist on NetworkX for a directed graph so it has no times.  

### This are the results we got: (time measured in seconds) <br />
# Graph with 100 nodes and 100 edges:

![100pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/100t.png) ![100pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/100g.png)
<br />
<br />
<br />

# Graph with 10000 nodes and 10000 edges:

![10000pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/10000t.png) ![10000pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/10000g.png)
<br />
<br />
<br />

# Graph with 100000 nodes and 100000 edges:

![100000pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/100000g.png) ![100000pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/100000t.png)
<br />
<br />
<br />

# Graph with 1000000 nodes and 1000000 edges:

![1000000pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/1000000g.png) ![1000000pic](https://github.com/Orya-s/OOP-ex3/blob/master/data/1000000t.png)
<br />
<br />
<br />

We compared the functions with Lenovo Yoga C930, 12GB RAM, 256SSD, i7 processor, 4 processor count.




 