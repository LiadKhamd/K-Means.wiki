# Building the program 
1. Build the project on Visual Studio 2015 with CUDA 8 support.
2. Set the .exe file on the same path in every machine.
1. Run the program with the number of processors -> number of machines. 

# Algorithm
1. MASTER process reads the data from "input.txt" file.
2. MASTER process broadcast k - **MPI**
3. MASTER process sends an equal number of points to each process - **MPI**
4. MASTER process send dt - **MPI**
5. Each process finds the current position of each own points (dt) - **CUDA**
```
xi(t) = xi + t*vxi
yi(t) = yi + t*vyi
zi(t) = zi + t*vzi
```
6. Find the shortest cluster - **OMP** 
```
All the processes do:

  Parallel for i to number of points:
    Each thread do for i to k - Find the shortest distance between the k distance.
    The shortest point (k) set in the point.cluster (k id)

```
7. Recalculate the clusters centers - **MPI & OMP**
```
Each process do:

I. Parallel for i to number of points:
     Sum the x, y, z to thread array.
     Count the number of point by point.cluster as a counter to thread array.

II. Parallel for i to k:
     Each thread do for i to number of thread:
       Sum the x, y, z and point.cluster (as a counter of number in this cluster).

III. Send to MASTER process the sum of each cluster points array

MASTER process:

I. Parallel for i to k:
     Each thread do for i to number of processes:
       Sum the x, y, z and point.cluster

II. Parallel for i to k:
      Divided the points coordinates (x,y,z) by number of points (points.cluster) in the cluster
```