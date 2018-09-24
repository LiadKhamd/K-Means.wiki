# Building the program 
1. Build the project on Visual Studio 2015 with CUDA 8 support.
2. Set the .exe file on the same path in every machine.
1. Run the program with the number of processors -> number of machines. 

# Algorithm
1. MASTER process reads the data from "input.txt" file.
2. MASTER process sends an equal number of points to each process.
3. Each process finds the current position of each point - **CUDA** 
```
xi(t) = xi + t*vxi
yi(t) = yi + t*vyi
zi(t) = zi + t*vzi
```
4. Find the shortest cluster - **CUDA** 