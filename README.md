# EXP 6: Series Queues with infinite capacity - Open Jackson Network

**Date:** 02/12/2026

## Aim

To find (a) average number of materials in the system (b) average number of materials in the each conveyor of (c) waiting time of each material in the system (d) waiting time of each material in each conveyor, if the arrival of materials follow Poisson process with the mean interval time 12 seconds, service time of lathe machine in series follow exponential distribution with service time 1 second, 1.5 seconds and 1.3 seconds respectively and average service time of robot is 7 seconds.

## Software Required

Visual components and Python

## Theory

### Open Jackson Networks

An open Jackson network is a system of $k$ service stations where station $i$ ($i = 1, 2, 3, \dots, k$) has the following characteristics.

- **(i)** An infinite queue capacity
- **(ii)** Customer arrive at station $i$ from outside of the system according to a Poisson processes with parameter $r_i$.
- **(iii)** $C_i$ servers at station $i$ with an exponential service time distribution with parameter $\mu_i$
- **(iv)** Customers completing service at station $i$ next go to station $j$.
- **(v)** Let $\lambda_j$ denote the total arrival rate of customers to the station $S_j$. Then the traffic flow equation is

  $$
  \lambda_j = r_j + \sum_{i=1}^{m} \lambda_i p_{ij}
  $$

## Procedure

1. Average number of customers in the system $S_j$ is $L_{S_j} = \frac{\lambda_j}{\lambda_j - \mu_j}$
2. Average number of customers in the overall system $L_S = \sum_{j=1}^k L_{S_j}$
3. Average waiting time in the system $W_S = \frac{L_s}{r_1 + r_2 + \dots + r_k}$

## Program

```python
arr_time=float(input("Enter the mean inter arrival time of objects from Feeder (in secs): "))
ser_time1=float(input("Enter the mean  inter service time of Lathe Machine 1 (in secs) : "))
ser_time2=float(input("Enter the mean  inter service time of Lathe Machine 2 (in secs) : "))
ser_time3=float(input("Enter the mean  inter service time of Lathe Machine 3 (in secs) : "))
Robot_time=float(input("Enter the Additional time taken for the Robot (in secs) : "))
lam=1/arr_time
mu1=1/(ser_time1+Robot_time)
mu2=1/(ser_time2+Robot_time)
mu3=1/(ser_time3+Robot_time)
print("------------------------------------------------------------------")
print("Series Queues with infinite capacity- Open Jackson Network")
print("------------------------------------------------------------------")
if (lam < mu1) and (lam < mu2) and (lam < mu3):
    Ls1=lam/(mu1-lam)
    Ls2=lam/(mu2-lam)
    Ls3=lam/(mu3-lam)
    Ls=Ls1+Ls2+Ls3
    Lq1=Ls1-lam/mu1
    Lq2=Ls2-lam/mu2
    Lq3=Ls3-lam/mu3
    Wq1=Lq1/lam
    Wq2=Lq2/lam
    Wq3=Lq3/lam
    Ws=Ls/(3*lam)
    print("Average number of objects in the system S1 : %0.2f "%Ls1)
    print("Average number of objects in the system S2 : %0.2f "%Ls2)
    print("Average number of objects in the system S3 : %0.2f "%Ls3)
    print("Average number of objects in the overall system    : %0.2f "%Ls)
    print("Average number of objects in the conveyor S1  : %0.2f "%Lq1)
    print("Average number of objects in the conveyor S2  : %0.2f "%Lq2)
    print("Average number of objects in the conveyor S3  : %0.2f "%Lq3)
    print("Average waiting time of an object in the conveyor S1 : %0.2f secs"%Wq1)
    print("Average waiting time of an object in the conveyor S2 : %0.2f secs"%Wq2)
    print("Average waiting time of an object in the conveyor S3 : %0.2f secs"%Wq3)
else:
    print("Warning! Objects Over flow will happen in the conveyor")
print("------------------------------------------------------------------")
```

## Output

```text
Enter the mean inter arrival time of objects from Feeder (in secs): 12
Enter the mean  inter service time of Lathe Machine 1 (in secs) : 1
Enter the mean  inter service time of Lathe Machine 2 (in secs) : 1.3
Enter the mean  inter service time of Lathe Machine 3 (in secs) : 1.2
Enter the Additional time taken for the Robot (in secs) : 6
------------------------------------------------------------------
Series Queues with infinite capacity- Open Jackson Network
------------------------------------------------------------------
Average number of objects in the system S1 : 1.40
Average number of objects in the system S2 : 1.55
Average number of objects in the system S3 : 1.50
Average number of objects in the overall system    : 4.45
Average number of objects in the conveyor S1  : 0.82
Average number of objects in the conveyor S2  : 0.94
Average number of objects in the conveyor S3  : 0.90
Average waiting time of an object in the conveyor S1 : 9.80 secs
Average waiting time of an object in the conveyor S2 : 11.34 secs
Average waiting time of an object in the conveyor S3 : 10.80 secs
------------------------------------------------------------------
```

<!-- Paste output screenshot here if needed -->

## Result

The average number of material in the system and in the conveyor and waiting time are successfully found.
