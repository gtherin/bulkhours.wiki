When giving a course, we want to link students notebooks cells with the teachers one:

![](https://github.com/guydegnol/bulkhours/blob/main/data/Evaluation.gif)

To do that, we need to tag a [cell](glossary#notebook_cell) with a unique id.
This is the purpose of the [magic command](glossary#magic_command) `evaluation_cell_id`
Let's look at the help menu of the command:

```console
%%evaluation_cell_id -h 

usage: %%evaluation_cell_id -i CELL_ID 
            [-t {base,checkboxes,bkcode,code_project,codetext,floatslider,formula,intslider,markdown,radios,bkscript,table,textarea}]
            [-w WIDGETS] [-l LABEL] [-o OPTIONS] [-d DEFAULT]
            [-u USER] [-a ANSWER] [-h] [-p PUPPET]
```

You have several types of cell available, 

