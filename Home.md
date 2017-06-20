# Welcome to the Korpus wiki!

We're working to create a corpus of annotated videos in A'ingae, which is a language isolate spoken in Ecuador and Columbia. These will be presented in an online website with time-aligned glossing, similar to the [IATH ELAN Text-Sync Tool](http://community.village.virginia.edu/etst/). Some initial code is borrowed from the ETST project linked above. We're also working on an offline mobile version that can be used by community members who may not have consistent internet access.

Tech stack:
* XML - the annotation files used by ELAN are `.eaf`, which is written in XML and can be parsed with DOM, SimpleXML, etc.
* PHP - the backend code written by the creators of ETST is in PHP, and we will probably expand on this code. We'll use AJAX for client-side interaction with PHP functions, esp. for the concordance/dictionary feature.
* HTML/CSS/Javascript - for front-end web development

We're currently testing development on a XAMPP/MAMP servers.