<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="ParalellProgramming-1.Count3s-MPI icon"></p>

<div align="center">

# Count 3s with MPI

**Counts how many 3s are in a list of numbers, split across several processes.**

</div>

Coursework: CIS-363-82A, Parallel Programming, first assignment.

## How it works

1. The first process reads the file, whose first number is the count of values that follow.
2. It sends an equal block to every other process.
3. Each process counts its 3s and `MPI_Reduce` adds up the totals.

If the count does not divide evenly by the number of processes, the remainder is not counted.

## How to run

Needs an MPI installation.

```sh
g++ create250t.cpp -o create250t && ./create250t
mpic++ count3s.cpp -o count3s
mpirun -np 4 ./count3s 250t.txt
```

`create10m.cpp` writes a much larger input, `array-values.txt` (50,000,000 values despite its name).

## Timing notes

`Timing Analysis.docx` records runs on a TACC cluster and discusses the overhead of starting processes.

## Credits

My own work for the course.
