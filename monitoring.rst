Monitoring & Tracking
=====================

Real-time metrics
-----------------

You can view a real-time overview of the cluster's status, job allocations, and power draw by clicking on the following link:

https://www.cropdiversity.ac.uk/top

  |top|

The more detailed look at server load and network metrics etc offered via the Ganglia software is sadly no longer supported.

Instead you are able to `ssh` from the head node into any worker node where you have a job running to perform basic diagnosis like running `top`, or looking at your job's temporary files to confirm it is running. This counts towards the jobs memory and CPU limits, and the session will end when the job ends.

Disk-usage summaries
--------------------

Information on your last seven days' worth of disk usage, across the Home, Projects, and Scratch areas, is available here:

https://cropdiversity.ac.uk/diskusage

  |diskusage|

.. |diskusage| image:: media/diskusage.png

.. note::
  You'll need to log in with your Crop Diversity username and password if you're not connecting via a :doc:`organizations` network address.

Login attempts
--------------

You can see where in the world people are logging into ``gruffalo`` using the map below:

https://cropdiversity.ac.uk/botplot

  |botplot|

.. |botplot| image:: media/botplot.png

Each pin represents a location where one or more IP addresses have attempted to log in (tracked over the last seven days). Successfull logins are coloured green, and unsuccessfull logins are coloured red, with the opacity of the pin fading over time, ie, more solid pins represent more recent attempts.
  

.. |top| image:: media/top.png
.. |ganglia| image:: media/ganglia.png

.. raw:: html
   
   <script defer data-domain="cropdiversity.ac.uk" src="https://plausible.hutton.ac.uk/js/plausible.js"></script>
