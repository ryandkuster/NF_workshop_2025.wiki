# Finding and Using Containers

One of the first steps in using existing hosted images is to find them. There are many sites hosting images, but it's important to select signed images from a trusted source. Fortunately, many of the commonly used images in bioinformatics are hosted via the BioContainers community project or similarly curated groups.

Good places to find bioinformatics containers include:
- [quay.io](https://quay.io)
- [dockerhub](https://hub.docker.com)
- [galaxy](https://depot.galaxyproject.org/singularity/) (warning, this index page takes some time to load)

## Find FastQC Image

Let's find the first application we want to use in our pipeline, FastQC.

[quay.io BioContainers FastQC](https://quay.io/repository/biocontainers/fastqc)

<img src='https://github.com/ryandkuster/NF_workshop/blob/main/images/quay_fastqc.png' width="800">

Although we can just pull the latest image, it's a good practice to look at the recent releases under the "tags" page to see if there are major security concerns. Additionally, providing a image link to a specific release will in theory keep your data analysis pipeline from having interoperability issues down the road if package updates suddenly produce output that clashes with downstream processes.

<img src='https://github.com/ryandkuster/NF_workshop/blob/main/images/quay_tags.png' width="800">

After assessing the tags and finding the desired version, click on "Fetch Tag" and choose a platform to see an easily copy-and-paste link to the container. For example, `quay.io/biocontainers/fastqc:0.12.1--hdfd78af_0`.

<img src='https://github.com/ryandkuster/NF_workshop/blob/main/images/quay_fetch.png' width="800">

## Using containers in nextflow pipeline processes

Assuming the environment you call a nextflow pipeline from has apptainer (singularity) enabled, you can call any tool with a corresponding docker/singularity image by adding the "container" variable to the `process directives`. Previously, we addressed adding a publish directory in this space.

For example, a process called `FASTQC` might have the following container statement:
```{nextflow}
process FASTQC {
    container = "quay.io/biocontainers/fastqc:0.12.1--hdfd78af_0"

    input:
        path fastq_file

...
}
```

You will also need the following somewhere in your pipeline (likely `nextflow.config` will be a good spot).

```
singularity {
    enabled = true
    cacheDir = "${SCRATCHDIR}/singularity/"
    autoMounts = true
}
```


