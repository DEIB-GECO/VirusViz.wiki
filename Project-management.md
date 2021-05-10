### Upload an existing project

<p align="center">
<img src="images/open1.png" width="600">
</p>


### Save project

<p align="center">
<img src="images/save1.png" width="600">
</p>

### Close project (return to VirusViz home)

<p align="center">
<img src="images/close1.png" width="600">
</p>



### Merge two projects

Once a project is open, it can be merged with an existing one.
We press "Merge Projects" on the top right corner of the page. 

<p align="center">
<img src="images/merge1.png" width="600">
</p>

Then select a project (with json or json.gz extension) from the local file system.

<p align="center">
<img src="images/merge2.png" width="400">
</p>

The two projects merged are shown in this tab, where we can choose the names of both origin projects and of the resulting merged project. 

<p align="center">
<img src="images/merge3.png" width="400">
</p>

When we press "Merge Projects", the VirusViz home will automatically show the new merged project, with the following characteristics:
* the number of sequences will be the sum of the two initial projects:
* the groups from the two initial projects are preserved and assigned to their initial group (marked with a prefix specifying this);
* the regions of the new project are the union of the regions of the two initial projects.

When using the 'Groups' or the 'Compare' pages, the user may use the new **sourceProject** metadata attribute to distinguish the sequences of the two initial projects.