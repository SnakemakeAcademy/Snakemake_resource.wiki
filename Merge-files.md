You can achieve this by using a python function as an input for your rule, as described in the snakemake documentation here.

Could look like this for example:

# Define input files
def gatk_inputs(wildcards):
    files = expand("Raw_calling/{sample}.g.vcf", sample=<samples list>)
    return files

# Rule
rule gatk:
    input: gatk_inputs
    output: <output file name>
    run: ...


https://stackoverflow.com/questions/44908069/snakemake-output-one-only-file-from-multiple-input-files-in-one-rule