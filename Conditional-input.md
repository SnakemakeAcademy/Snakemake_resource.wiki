What you can do is an "inline if":

rule a:
    input:
        name="some/file.txt" if config["condition"] else "other/file.txt"
    ...

You have to think of input and output as function (in fact decorator) invocations with optional keyword arguments. Above would translate to

@workflow.input(name="some/file.txt" if config["condition"] else "other/file.txt")
