# Algorithm
1. MASTER process reads the data from "input.txt" file.

### Init work
2. MASTER process broadcast k - **MPI**

3. MASTER process sends number of points to processes - **MPI**

## Iteration
4. MASTER process send dt - **MPI**

5. Each process finds the current position of each own points (dt) - **CUDA & OMP**

```
xi(t) = xi + t*vxi
yi(t) = yi + t*vyi
zi(t) = zi + t*vzi
```

6. Find the shortest cluster - **CUDA & OMP**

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
      Divided the points coordinates (x,y,z) by number of points (points.cluster) in the cluster - if no point in the                               
      cluster the old cluster will be taking
```

### Check condotion
8. Check if there is point that move to another cluster - **MPI & OMP**

```
Each process check if his point moved to another cluster
Sent to MASTER
MASTER check if there is or not the the answer from the processes
```

9. Calculate the quality of the result - **MPI & OMP**

```
Each process create K arrays - each array contained the point in the same cluster
Each process send the K arrays to process with rank -1
MASTER get the point in the each cluster from all process
Each process ask MASTER to work
MASTER sent the point in the same cluster or that isn't work
Process find and send the largest distance between two points of this cluster
MASTER calculate the q
```

10. MASTER check all the termination condition and sent to other if there is more iteration

### Project result
11. Write the finish time, quality measure of the result and the clusters to file - "output.txt"