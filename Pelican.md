Pelican is a static site generator, written in Python. It is a very simple and easy to deploy. It allows to generate HTML pages from Markdown documents. The page can be visualized when running pelikan server on **192.168.1.94:8000**



## Install python-pelican
There is a Fedora package.
```
# dnf install python-pelican
```
This will install the package with all its dependencies

Create a directory where contents will be stored:
```
$ mkdir /storage/tth_blog/
```
Change directory to tth_blog, and run the following command to initialize:
```
$ pelican-quickstart
```
Answer the questions. Do not specify a site URL as we will only run locally for testing before publishing.

Now, write a _.md_ file in the content directory and run at the root directory:
```
$ pelican content
```
Change directory to ```output``` and run:
```
$ python -m SimpleHTTPServer
```
Now visit the 192.168.1.94:8000 page. Control + C to stop the server.






## Resoources
* [Pelican documentations]{http://docs.getpelican.com/en/3.6.3/#}
* [make a static website with pelican]{http://nafiulis.me/making-a-static-blog-with-pelican.html}
* [jotham blog]{http://jotham-city.com/blog/2015/01/14/migrating-from-octopress/}
