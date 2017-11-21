# Submitting a Single Serial Job
Once the serial processing executable, a.out, is compiled, a job script will need to be created for Slurm. Here is a sample command script that uses (of course) 1 CPU.
  
    #!/bin/bash
    # serial job using 1 node and 1 processor,
    # and runs for 4 hours (max).
    #SBATCH -N 1  # node count
    #SBATCH --ntasks-per-node=1
    #SBATCH -t 4:00:00
    # sends mail when process begins, and`
    # when it ends. Make sure you define your email
    #SBATCH --mail-type=begin
    #SBATCH --mail-type=end
    #SBATCH --mail-user= yourNetID@princeton.edu

    cd /home/bill/my_serial_directory
    ./a.out
 
If the script is stored in a file named serial.cmd, then the job can be submitted to slurm with the command:

    sbatch serial.cmd
 
## Submitting Multiple Serial Tasks with a Single Job
_NOTE: Do not use this method if the multiple serial tasks running as part of a single job are expected to have significantly different execution times. This will result in tying up idle processors_.
 
Once the serial executable, a.out, is compiled, a job script will need to be created for Slurm. Here is a sample command script which schedules multiple instances of a serial task.
 

    #! /bin/bash
    #
    #SBATCH -N 1  # node count
    #SBATCH --ntasks-per-node=10
    #SBATCH -t 4:00:00
    # sends mail when process begins, and
    # when it ends. Make sure you define your email
    #SBATCH --mail-type=begin
    #SBATCH --mail-type=end
    #SBATCH --mail-user= yourNetID@princeton.edu

    # Run instance of the serial job with unique parameters

    for ((myproc=1; myproc<=$SLURM_NPROCS; myproc++)) do
       ./a.out $myproc > test-$myproc.out &
    done
    wait

If the script is stored in a file named mixed.cmd, then the job can be submitted to slurm with the command

    sbatch mixed.cmd
