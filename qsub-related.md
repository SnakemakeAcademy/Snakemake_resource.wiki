## How to load modules in the `snakemake` file

```

```

## How to redirect e and o files

### Direct to a folder 
```
###  -e and -o options work with only a directory to.
snakemake --cluster "qsub -t {threads} -o path/to/desired/stdout -e path/to/desired/stderr"
```

### multiple log files per rule.

```
rule myrule: 
     input: 
         "{mywildcard}.in.txt" 
     output: 
         "{mywildcard}.txt 
     log: 
         stdout="log/mycommand/{mywildcard}.stdout", 
         stderr="log/mycommand/{mywildcard}.stderr", 
     shell: 
         "mycommand {input} {output} > {log.stdout} 2> {log.stderr}" 

```

### Use `params` to customize the name

```
params: name="bam-sort-{f}"
and then run like so:
snakemake --cluster "<skip> -o logs/{params.name}-%j.out"

```