# Tropomi2grid quick start

## How does Grid work

You interact with the Grid via the UI machine `ui.grid.sara.nl`. You describe each job in a `JDL` (Job Description Language) file where you list which program should be executed and what are the worker node requirements. From the UI, you submit jobs to multiple clusters with `glite-*` commands. The resource broker, called `WMS` (short for Workload Management System), accepts your jobs, assigns them to the most appropriate `CE` (Computing Element), records the jobs statuses and retrieves the output.

* [Grid WMS animation](https://mooc-inst.gridmooc-surfsara.vm.surfsara.nl/mooc/animations/wms.html)
* [Grid job status animation](https://mooc-inst.gridmooc-surfsara.vm.surfsara.nl/mooc/animations/wms_with_status.html)

## Preamble 

In order to run your work on the Grid, you need:

1. A personal `Grid Certificate`, so that you will be identified on the various clusters. It is issued by a Certificate Authority (CA) and contains your name and your organisation.
2. A UI account on `ui.grid.sara.nl`, so that you can interact with the Grid.
3. A `projects.nl/tropomi` VO membership (Virtual Organisation), so that you can run your jobs on certain clusters.

## Simple example

Login to the UI:

```sh
ssh hhu@ui.grid.sara.nl
```

* Create a proxy valid for a week:

```sh
startGridSession projects.nl:/projects.nl/tropomi
```

* Get the example and compile it:

```sh
cp /tmp/tropomi/fractals.c .
cc fractals.c -o fractals -lm
```

* Run it locally with a set of parameters:

```sh
./fractals -o output -q 0.184 -d 2280 -m 4400 # try different parameters: -q 0.184 -d 2280 -m 4400
```

* Display the image:

```sh
cp /tmp/tropomi/convert .
./convert output "output.png"
display output.png
```

You also need to specify in the JDL the content of the in- and output sandboxes. These sandboxes allow you to transfer data to or from the Grid. The input sandbox contains all the files that you want to send with your job to the worker node, like e.g. a script that you want executed. The output sandbox contains all the files that you want to have transferred back to the UI.


## Next: Pilot jobs

