# How to connect from home to TDK machines?
## Undergraduate students
If you only need a command-line access (no GUI) then you may SSH to **csl2.cs.technion.ac.il** and from there SSH to one of our TDK machines (note that t2 cannot be accessed from outside the Technion).

Alternatively, and in particular if you need a GUI access to the machine, you need to get a VDI (Virtual Desktop Infrastructure). Follow the [guidelines](http://cswp.cs.technion.ac.il/vdi-services/) explained in the system site.

## Graduate students
You may of course use the VDI as described above. In case you only need SSH access, then login to csm.cs.technion.ac.il, and from csm you may SSH to the target machine.


# How to SSH to a Linux machine from Windows?
There are plenty of SSH clients available for Windows. We strongly recommend [MobaXterm](https://mobaxterm.mobatek.net/). This is a very convenient client, that also allows to open Linux graphical apps in your Windows environment.

# How to create a Linux virtual machine (VM)?
A new infrastructure that we use called VRA, allows to create a VM *independently* via a dedicated Web interface. To create a VRA VM you need to:
1. Send a mail to Oren, asking for a permission to create VMs.
1. When approved, follow the [instructions](http://cswp.cs.technion.ac.il/vra-access-details-how-to-browse-request-new-vm-and-work/) explained in the System's site. Note that steps 1-2 are not relevant.

# How to execute a long-running process on Linux?
If you need to execute a long-running process in your Linux machine, use the **screen** tool. Here is a [short video tutorial](https://www.youtube.com/watch?v=3txYaF_IVZQ) explaining the basics. You may also check this [written tutorial](https://kb.iu.edu/d/acuy).

# How to execute SPARQL queries?
If you need to execute SPARQL queries against the DBPedia or JBS datasets, we recommend on using our eLinda endpoint that is available at http://tdk-p6.cs.technion.ac.il:8081/search.html.

Settings:
* Set the graph name (second setting on the right). Use http://dbpedia.org for DBPedia, and http://jbs.technion.ac.il for JBS.
* For your convenience, you may define prefixes using the *Prefixes* button. Recommended prefixes for JBS are:
  * PREFIX jbr: <http://jbs.technion.ac.il/resource/>
  * PREFIX jbo: <http://jbs.technion.ac.il/ontology/>

Note: [this google document](https://docs.google.com/document/d/1MhTRhy99P_DytAVrMufJRUMmfHu16vKDs2y2jmT3pXo/edit?usp=sharing) contains popular queries for the JBS dataset.

# How to access the SPARQL server from my code?
If you use JavaScript then you may want to utilize the API written by Tal Yahav [as explained here](https://github.com/TechnionTDK/project-guidelines/wiki/SetupWebAppProject).

If you wish to access the endpoint from Java code (or from Android), then you should probably use the [Jena Query API](https://jena.apache.org/documentation/query/app_api.html). 