The goal is to integrate automated testing of assignments into the broader RPI infrastructure so that faculty can incorporate automated testing of notebooks. 

### Autograding Level 0 Userstory
Tests integrated into notebooks can be run by students directly on Google Colab, run locally, or run on Binder.  [Gopher Grader](https://github.com/data-8/Gofer-Grader) can facilitate this testing of Python and an example of this can be found [here](http://rpi.analyticsdojo.com/mgmt6560-sp19/assignments/assignment1/) with all of integrated [testing files](https://github.com/rpi-techfundamentals/spring2019-materials/tree/master/02-intro-python/hm-01). Would be good to include a similar opportunity with R, though I'm not sure the tools could be integrated. 

Students can submit PDF that shows tests were passed. A problem is that students could change tests. 

### Autograding Level 1 Userstory - Submitty
In addition to Level 0, there is a script by which you can take an uploaded notebook and run it such that it outputs a structured file of the tests which were passed and the number of points given.  [Gopher Grader Service Could Be Useful](https://github.com/data-8/gofer_service)  could be useful for understanding how to do this. 

### Autograding Level 1A Userstory - Github Desktop/TravisCI
A key problem with OKPY and Submitty is that it relies on a Server based infrastructure that has to be configured and run by some faculty or school support group. Currently [Github Classroom](https://classroom.github.com) enables rendering of Jupyter notebooks, making it a good platform for reviewing assignments.  TravisCI could be used to autograde assignments.     

In addition to Level 0, there is travisCI configuration which kicks off an Autograding script.  The script updates a central database/google excel sheet or maybe just emails instructor with grades. Ideally eventually ports to LMS.   

### Autograding Prep Userstory 
To help someone create tests, the carme auto grading tool should facilitate creating of tests files. 

Potential Autograding Tools
- [Gopher Grader](https://github.com/data-8/Gofer-Grader)
- [Gopher Grader Service Could Be Useful](https://github.com/data-8/gofer_service)  
- [Github Classroom](https://classroom.github.com)
- [Github Classroom Example](http://archive.analyticsdojo.com/mgmt6560-sp18/assignments/assignment1/)
- [Submitty](https://github.com/Submitty/Submitty)
- [Travis-CI](https://travis-ci.org)
- [NB-Grader](https://github.com/jupyter/nbgrader)
- [OKPY](https://github.com/okpy/ok)
- [R](https://github.com/rpi-techfundamentals/hm-05-starter) R based auto grading.  
- [NB to Gradescope](https://github.com/DS-100/nb-to-gradescope)