Welcome to the garuda wiki!

Application to visualize user-requested NEXRAD data.

<h1><pre><b>Napkin Diagram</b></pre></h1>

![Garuda Napkin Diagram](https://courses.airavata.org/garuda/diagram/napkin_diagram.jpeg)

<h1><pre><b>Architecture Diagram</b></pre></h1>

![Garuda Architecture Diagram](https://courses.airavata.org/garuda/diagram/Architecture_diagram.jpg)

<pre>
Try this data request for map rendering because the time range is small and chances are data for that time won't be available.
Sr.No Station   Date.         Time slot 
1.     KABX  02-01-2022  00:12:00 - 00:17:59
2.     KAMA  02-07-2022  00:00:00 - 00:05:59
3.     KABX  02-07-2022  00:30:00 - 00:59:59
4.     KFWS  02-09-2022  00:00:00 - 00:05:59
5.     KSOX  02-03-2022  00:00:00 - 00:05:59
6      KFSX  02-04-2022  00:12:00 - 00:17:59
7.     KCLX  02-04-2022  00:00:00 - 00:05:59
8.     KDMX  01-31-2022  00:00:00 - 00:05:59
</pre>

# System Components
* [Web Application](https://github.com/airavata-courses/garuda/tree/feature_web_app)
* [API Gateway](https://github.com/airavata-courses/garuda/tree/feature_api_gateway)
* [Request Queue](https://github.com/airavata-courses/garuda/tree/feature_queue_worker)
* [Queue Worker](https://github.com/airavata-courses/garuda/tree/feature_queue_worker) 
* [Data Extractor](https://github.com/airavata-courses/garuda/tree/feature_data_extractor)
* [Database Middleware](https://github.com/airavata-courses/garuda/tree/feature_db_middleware)
