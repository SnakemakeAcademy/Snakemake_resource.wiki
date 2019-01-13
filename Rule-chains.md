```
rule fastqc_trim_galore:
    input:
        read1 = rules.fastp.output.out_fq1
        #read1=TRIM_GALORE + "{sample}_trimmed.fq",
        #read2=TRIM_GALORE + "{sample}_2_trimmed.fq",
    #group: "read_processing"
    params: TRIM_GALORE_FQC
    output:
        out_fq1=TRIM_GALORE_FQC + "{sample}_trimmed_fastqc.zip",
        #out_fq2=TRIM_GALORE_FQC + "{sample}_2_trimmed.fq_fastqc.zip"
    shell:
        '''
fastqc {input.read1} -o {params}
'''
