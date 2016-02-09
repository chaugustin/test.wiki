# Using Research Computing systems

##Logging In

Logging in uses Princeton LDAP authentication. Please log in using "ssh". You may be prompted for a password. If that is the case, please enter your LDAP password.

##Running Programs
Programs are scheduled to run using the **sbatch** command, a component of Slurm.  Your job will be put into the appropriate quality of service (qos) based on time limits requested.  For further information, see the Usage Guidelines section for the system you are using and, the sbatch man page.

##Compiling parallel MPI programs

By default, the Intel compilers will be used for all Fortran and C code:
 

    module load openmpi
    mpif77 myMPIcode.f
    mpif90 myMPIcode.f
    mpicc myMPIcode.c

##Submitting a Parallel Processing Job

Once the parallel processing executable, a.out, is compiled, a job script will need to be created for Slurm. Here is a sample command script, parallel.cmd, which uses 16 CPUs (8 CPU cores per node).
 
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
 
To submit the job to the batch system, use:
 
    sbatch parallel.cmd

## Useful commands

|Command|Synopsis
|-------|--------|
|sinfo|Shows how  nodes are being used.|
|sshare/sprio|Shows the priority assigned to queued jobs.|
|squeue or qstat|Shows jobs in the queues.|
|smap/sview|A graphical display of the queues.|
|slurmtop|A text based view of the cluster nodes|




