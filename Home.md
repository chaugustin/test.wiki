# Using Research Computing systems

##Logging In

Use your Princeton (LDAP) netid and password to login to the Research Computing systems. Please log in using "ssh". You may be prompted for a password. If that is the case, please enter your LDAP password.

##Running Programs
Programs are scheduled to run using the **sbatch** command, a component of Slurm.  Your job will be put into the appropriate quality of service (qos) based on the time limits requested.  For further information, see the [Usage Guidelines](#usage-guidelines) section for the system you are using and, the **sbatch** man page.

##Running Programs on Hecate
The architecture of the **Hecate** system is very different than the other clusters.  See "[Instructions for Using Hecate](https://www.github.com/chaugustin/test/wiki/using-hecate)" for details on using **Hecate**.

##Running Programs on bd (BigData)
The bd cluster is designed for running "big data" programs using Hadoop.  For more information about this cluster see [Using the bd Cluster](http://www.princeton.edu/researchcomputing/computational-hardware/hadoop/)

##Compiling parallel MPI programs

The Gnu and Intel compilers are installed on all the clusters. The standard MPI implementation is OpenMPI, which supports the Infiniband infrastructure.  Intel MPI is also available. 

To set up your environment correctly, it is highly recommended to use the module command. This is a utility to correctly set your environment without having to know all the paths to the executables. Different environments can be set quickly allowing useful comparisons of code compiled with different executables. In most cases a simple
_module load openmpi_ command can be issued setting up your environment to use the latest openmpi as well as the Intel compilers.

To set up your environment.  By default, the Intel compilers will be used for all Fortran and C code:
 
    module load openmpi

To compile Fortran code:

    mpif90 myMPIcode.f

To compile C code:

    mpicc myMPIcode.c

###Compiling Vectorized code on Della with Intel Compilers

Due to the mixed architecture of **della**, using the Intel compiler flag, -xhost, can result in poor performance or error messages.  Compiling with -xhost on the head node (an ivybridge) will produce code optimized for the ivybridge processors. As a result, when run on the older westmere nodes, the executable will fail with an error message similar to: "Please verify that both the operating system and the processor support Intel(R) F16C and AVX1 instructions."  When running on the newer haswell nodes, the code will run run below optimal performance.  The recommended solution is to use the -ax flag to tell the compiler to build a binary with instruction sets for each architecture, and choose the best one at runtime.  For example, instead of -xAVX or -xhost, use: -axCORE-AVX2,AVX,SSE4.2.

###Compiling CUDA programs on macmillan

To use the current CUDA compiler and libraries on the **macmillan** cluster, use:

    module load cudatoolkit
    nvcc myCUDAcode.cu

##Submitting a Parallel Processing Job

Once the parallel processing executable, a.out, is compiled, a job script to run it will need to be created for Slurm. Here is a sample command script, parallel.cmd, which uses 16 CPUs (8 CPU cores per node).  In most cases, you should specify --ntasks-per-node to be equal to the number of cores/node on the system where the job will run.  For Adroit, this is 8, for Tiger it is 16.  See the [Cluster Configuration](https://github.com/chaugustin/test/wiki/Cluster-configuration) table for details for each cluster.  If you need help with job submission parameters, send e-mail to cses@Princeton.edu or come to one of the twice-weekly [Help Sessions](http://www.princeton.edu/researchcomputing/events/).
 
MPI job:
 
    cd my_mpi_directory
    cat parallel.cmd
 
    #!/bin/bash
    # parallel job using 16 processors. and runs for 4 hours (max)
    #SBATCH -N 2   # node count
    #SBATCH --ntasks-per-node=8
    #SBATCH -t 4:00:00
    # sends mail when process begins, and
    # when it ends. Make sure you define your email
    #SBATCH --mail-type=begin
    #SBATCH --mail-type=end
    #SBATCH --mail-user=yourNetID@princeton.edu

    # Load openmpi environment
    module load openmpi
 
    srun  ./a.out


_(NOTE: Change "yourNetID" to your own NetID in the above script.)_

To submit the job to the batch system, use:
 
    sbatch parallel.cmd

### OpenMP or threaded applications

While the above works fine for parallel jobs, to run an OpenMP job or threaded application one must change the srun parameters.  Since srun launches a process per core allocated, for these type of jobs you only want to launch a single process and allow the threads to use all the allocated cores.  To launch this type of job you can use:

    #!/bin/bash
    # OpenMP/Multithreaded job using 12 cores and runs for 4 hours (max)
    #SBATCH -N 1   # node count -- For OpenMP this must be 1
    #SBATCH --ntasks-per-node=12  #number of threads desired
    #SBATCH -t 4:00:00
    srun -n 1 --cpu-bind=none a.out

or better yet, simply DON'T use srun at all for serial or multithreaded jobs.

    ./a.out

For more details on submitting serial jobs, see [Running Serial Jobs](https://github.com/chaugustin/test/wiki/Running-serial-jobs)

###GPU Usage (on Tiger)

GPU nodes are only available on **Tiger**.  To allocate a job using the GPUs (up to 4 per node)  you will need to add another specifier to the #SBATCH command requesting the number of GPUs and sending the job to the GPU partition.  Because of the way that the GPU's are laid out on a node, you must allocate both sockets if you require more than 2 GPUs.

    #SBATCH -N 1
    #SBATCH --ntasks-per-node=4
    #SBATCH --ntasks-per-socket=2
    #SBATCH --gres=gpu:4

## Useful commands

|Command|Synopsis
|-------|--------|
|**sinfo**|Shows how  nodes are being used.|
|**sshare/sprio**|Shows the priority assigned to queued jobs.|
|**squeue** or **qstat**|Shows jobs in the queues.|
|**smap/sview**|A graphical display of the queues.|
|**slurmtop**|A text based view of the cluster nodes|

## Usage Guidelines

[Adroit Usage Guidelines](http://www.princeton.edu/researchcomputing/computational-hardware/adroit/user-guidelines/)  
[Della Usage Guidelines](http://www.princeton.edu/researchcomputing/computational-hardware/machine-2/user-guidelines/)  
[Hecate Usage Guidelines](http://www.princeton.edu/researchcomputing/computational-hardware/machine-3/user-guidelines/)  
[Nobel Usage Guidelines](http://www.princeton.edu/researchcomputing/computational-hardware/nobel/usage-guidelines/)  
[Orbital Usage Guidelines](http://www.princeton.edu/researchcomputing/computational-hardware/machine-5/user-guidelines/)  
[Tiger Usage Guidelines](http://www.princeton.edu/researchcomputing/computational-hardware/tiger/user-guidelines/)  
[Mcmillan Usage Guidelines](http://www.princeton.edu/researchcomputing/computational-hardware/experimental-systems/mcmillan/)  




