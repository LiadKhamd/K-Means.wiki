# Building the program 
1. Build the project on Visual Studio 2015 with CUDA 8 support.
2. Set the .exe file on the same path in every machine.
1. Run the program with the number of processors -> number of machines. 

# Algorithm
1. MASTER process reads the data from "input.txt" file.
2. MASTER process broadcast k. - **MPI**
3. MASTER process sends an equal number of points to each process. - **MPI**
4. Each process finds the current position of each point (dt) - **CUDA**
```
xi(t) = xi + t*vxi
yi(t) = yi + t*vyi
zi(t) = zi + t*vzi
```
5. Find the shortest cluster - **OMP** 
```
Each process do it's own increased points:
Parallel for i to number of points - Calculate the distance of each point to k clusters points.
Parallel for i to k - Find the shortest distance between the k distance.
```
6. Recalculate the cluster centers - **OMP**
'''
Each process do it's own increased points:
Parallel for i to k - Sum of (x,y,z) the distance of each point to k point.
Parallel for i to k - Find the shortest distance between the k distance.
'''