Instructions for running the binaries:

1. Unzip the archive ANT.zip

2. Open command line in the unzipped folder

3. Run WebCrawler.exe url1 url2 url3 ..., where url1, url2, url3, ..., urln are seed URLs.

4. Enter the values during the execution of a program:

	a) worker queue size (maximum number of links that is stored in worker before it asks the webgraph to get a new batch)

	b) number of workers (number of separate threads that perform crawling)

	c) number of nodes

Although you can experiment with parameters (a) and (b), web crawler performs better with ~15-20 threads with a uniform distribution of nodes; that is, if you are trying to collect 1000 nodes with 10 threads, value of 100 for queue size is considered ideal, as it probably won't perform read operations from the webgraph and every thread will be performing crawl iterations.

5. Wait for program to calculate the values (diameter is only calculated for webgraphs that have < 1000 nodes) and open the visualization. In case the visualization in the browser is not opened automatically, go to Visualization folder and open Webgraph.html file.
