
##Compiling parallel MPI programs with MPT

    module load mpt/intel

    mpif90 myMPIcode.f
    mpicc myMPIcode.c

##Submitting an MPT Job

Once an executable is compiled, a job script needs to be created for SLURM. Here are three sample command scripts. Note that though **Hecate** is a shared memory system, the processors are organized into cpu sets, where each virtual node has 6 processors. The --ntasks-per-socket keyword must always be set to 6, so as to allocate an entire CPU socket.

##1. Pure MPI job example:

    #!/bin/bash
    # parallel job using 12 processors and runs for a max of 4 hours.
    #SBATCH --ntasks=12
    #SBATCH --ntasks-per-socket=6
    #SBATCH -t 4:00:00
    #
    #
    module load mpt/intel
    srun my-mpy-code.exec

##2. OpenMP job example:

    #!/bin/bash
    #SBATCH --ntasks=12
    #SBATCH --ntasks-per-socket=6
    #SBATCH -t 4:00:00
    #
    export OMP_NUM_THREADS=12
    srun -n1 my-openmpi-code.exec

##3. Hybrid job example:

    #!/bin/bash
    #SBATCH --ntasks=12
    #SBATCH --ntasks-per-socket=6
    #SBATCH -t 10:00:00
    #
    #
    #
    module load mpt/intel
    # Number of OpenMP threads must be set explicitly
    export OMP_NUM_THREADS=6
    # Set unlimited soft stack size limit for OMP
    ulimit -Ss unlimited
    #
    # 2 MPI processes, 6 OpenMP threads each
    srun -n 2 my-hybrid-code.exec

To submit the job to the batch system, use:
sbatch <slurm_script_name>

##4. MPI partial allocations:

    #!/bin/bash
    # parallel job using 10 processors,and runs for a max of 4 hours.
    # MUST allocate full sockets!
    #SBATCH --ntasks=12
    #SBATCH --ntasks-per-socket=6
    #SBATCH -t 4:00:00
    #
    module load mpt/intel
    srun -n 10 --cpu_bind=cores my-mpt-code.exec
 

##5. Interactive Job:

To start an interactive job on 6 cores.

    salloc --ntasks=6 --ntasks-per-socket=6 -t 2:00:00

Once you have the allocation, it now depends on the job type:

    Serial:  srun -n 1 myprogram
    Shell:  srun -n 1 bash -i
    MPI: srun myprogram

Compiling and Submitting OpenMPI Jobs (not recommended)

While it is possible to build and run jobs using OpenMPI instead of MPT, this is not recommended on **Hecate**. Performance using OpenMPI is significantly worse than with MPT.
