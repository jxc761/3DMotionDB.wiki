
###How to activate maxwell?

Follow the instructions on this page:

http://support.nextlimit.com/display/mxdocsv3/Windows+Install+and+Licensing

Notes: 

1. To active Maxwell Render, you may need a RML license. Our RLM license server is called: 

	hpcmaster.case.edu

2. Install a Maxwell Render on your computer. This makes things easier. 

###How to learn maxwell?

The first document you should read:

http://support.nextlimit.com/display/mxdocsv3/Maxwell+Render+V3+Documentation/

You can learn the most basic 3D render concepts, like Camera, Material and Lighting, and how Maxwell Render defines them from this docuement.

Besides, Maxwell Render provides a Python binding by which user can open, create, edit and save Maxwell scenes easily. My suggestion is learning it by examples:

http://support.nextlimit.com/pages/viewpage.action?pageId=4522230

Notes:
 
1. Here are some 3D Models with maxwell materials:

	https://www.dropbox.com/sh/m350sly7v321ohq/AAA-48gL4FbZLX3IIdmESOI-a?dl=0

2. Plugin Development Manual:

	http://support.nextlimit.com/display/plugdevspace/Home

	In PyMaxwell, there is also a Help document.




###How to use HPC?
Get to know HPC by browsing this site:
https://sites.google.com/a/case.edu/hpc-upgraded-cluster/

You can learn how to access HPC and how to submit job on HPC from this website. You need have some ideas about the basic shell programming elements, like variable, for and if. The most important command for the job submission is 'qsub'.

Besides, you may need launch Maxwell Render from the command line. The code to do this is

		module load maxwell
		maxwell
		
The following pages describe all the commands and arguments available in Maxwell.

http://support.nextlimit.com/display/mxdocsv3/Command+Line

http://support.nextlimit.com/display/mxdocsv3/Parameters

###How to learn SketchUp?

We don't care how to make 3d model right now. But sometimes we may need to use its embedded Ruby application programming interface (API). If you don't konw Ruby, don't worry. It is very simple. Just try examples given in this book: *Automatic SketchUp: Creating 3-D Models in Ruby*. You can learn both Ruby and SketchUp from this book.

Manual
http://www.sketchup.com/intl/en/developer/index

###Motion Blur

* Motion Blur in Maxwell 

  http://support.nextlimit.com/display/maxwelldocs/Motion+Blur

* Papers:

  I hope these articles can help you get some idea about the challenges in motion blur.


  [1] MCGUIRE M., HENNESSY P., BUKOWSKI M., OSMAN B., A reconstruction filter for plausible motion blur. In I3D(2012)

  [2]NAVARRO F., SERÓN F. J., GUTIERREZ D., Motion blur rendering: State of the art. Computer Graphics Forum 30, 1(2011)

  [3]Jean-Philippe Guertin, Morgan McGuire, Derek Nowrouzezahrai,A Fast and Stable Feature-Aware Motion Blur Filter, In HPG(2014)

### Articles about plugin development

[1] Sharing data between SketchUp Ruby and Javascript

http://sketchupapi.blogspot.com/2008/02/sharing-data-between-sketchup-ruby-and.html

[2] SketchUp Ruby Interface to JavaScript

http://www.martinrinehart.com/models/rubies/ruby2javascript_javascript2ruby.html