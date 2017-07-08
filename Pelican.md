# Pelican blog

Pelican is a static site generator, written in Python. It is a very simple and easy to deploy. It allows to generate HTML pages from Markdown documents. The page can be visualized when running pelican server on **192.168.1.94:8000**

In the case of TTH, we will use Pelican only to visualize what the blog looks like.
Once the visualization is OK, Nginx will take the relay to show the content.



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
**_NOTE_**: this directory is refered in some _.html_ pages as **{{ SITEURL }}**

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

### configuration

**_NOTE_**: the current configuration differs from the default one as it has been
set to answer our needs. The ```Makefile``` has been particularly modified and simplified.

Once installed, the default directory structure looks like this:
```
yourproject/
├── content
│   └── (pages)
├── output
├── develop_server.sh
├── fabfile.py
├── Makefile
├── pelicanconf.py       # Main settings file
└── publishconf.py       # Settings to use when ready to publish
```

After some rework, here is the project directory:

```
├── bower.json
├── .bowerrc
├── content_dev
├── content_prod
├── develop_server.sh
├── extra
├── fabfile.py
├── fabfile.pyc
├── Makefile
├── output_dev
├── output_prod
├── pelicanconf.py
├── pelicanconf.pyc
├── pelican-plugins
├── pelican-themes
├── publishconf.py
├── publishconf.pyc
├── README.md
```
#### directory and file contents

The main configuration file is _pelicanconf.py_.

### bower

[Bower](https://bower.io/) is a package manager for the web. It manage all components
of the project that contains HTML, CSS, JavaScripts, fonts or image.

* Install bower: ```$ npm install bower -g```
* configure: write the ```.bowerrc``` at the root of your project directory. For convenience,
the ```bower_components``` directory (where package will be stored) has been placed in our
pelican theme directory, ```material-TTH```.
* install and update package:
```
$ bower install MyPackage -S
$ bower update MyPackage -S
```

* list installed packages:
```
$ bower list
```

More commands [here](https://bower.io/docs/api/).

### themes
Themes are stored in the ```pelican-themes``` directory. Each theme folder is
composed of one folder for everything CSS/style related and one for all HTML/content files.

```
$ tree -a -L 2 material-TTH
├── bower_components
│   ├── material-design-lite
│   ├── font-awesome
│   ...more packages
└── templates
    ├── archives.html         // to display archives
    ├── period_archives.html  // to display time-period archives
    ├── article.html          // processed for each article
    ├── author.html           // processed for each author
    ├── authors.html          // must list all the authors
    ├── categories.html       // must list all the categories
    ├── category.html         // processed for each category
    ├── index.html            // the index (list all the articles)
    ├── page.html             // processed for each page
    ├── tag.html              // processed for each tag
    └── tags.html             // must list all the tags. Can be a tag cloud.
```

## Run pelican

1. start/stop the server
```
$ make startserver
$ make stopserver
```
2. manage input/output directories

## make a new post

### site generation
 convert your content into HTML via the pelican command:
 ```
 pelican /path/to/your/content/ [-s path/to/your/settings.py]
 ```
```
$ fab make_entry:"New Post"
```
or
```
$ make newpost NAME='Your Exciting Post Name Here'
```

### URL settings
The first thing to understand is that there are currently two supported methods for URL formation: relative and absolute. Relative URLs are useful when testing locally, and absolute URLs are reliable and most useful when publishing.

### common variables for publishing
* output file 	The name of the file currently being generated. For instance, when Pelican is rendering the home page, output_file will be “index.html”.

* articles 	The list of articles, ordered descending by date. All the elements are Article objects, so you can access their attributes (e.g. title, summary, author etc.). Sometimes this is shadowed (for instance in the tags page). You will then find info about it in the all_articles variable.

* dates 	The same list of articles, but ordered by date, ascending.

* drafts 	The list of draft articles

* tags 		A list of (tag, articles) tuples, containing all the tags.

* categories 	A list of (category, articles) tuples, containing all the categories and corresponding articles (values)

* pages 	The list of pages

* hidden_pages 	The list of hidden pages

### plugins

## run production on Nginx

The _devserver_ is just a wrapper around python -m SimpleHTTPServer, which as the name suggests is a very simple web server that does not have all the rewriting features of nginx. The best solution here is to install and configure nginx to match the server-side configuration.

This is done with this entry:
```
/etc/nginx/conf.d/20-blog
--------------------------
server {
        listen 80;
        listen 443 ssl;

        server_name blog.thetradinghall.com;
        root /storage/tth_blog/output_prod;
        include /etc/nginx/ssl/blog.ssl.conf;
        error_log /storage/log/blog/blog.error.log info;

        location /.well-known/acme-challenge/(.*) {
              add_header Content-Type application/jose+json;
        }
}
```


## manage css frameworks
We use [bower](https://bower.io/) to manage our CSS framework.


## Resources
* [Pelican documentations](http://docs.getpelican.com/en/3.6.3/#)
* [make a static website with pelican](http://nafiulis.me/making-a-static-blog-with-pelican.html)
* [jotham blog](http://jotham-city.com/blog/2015/01/14/migrating-from-octopress/)
* [Icons](https://icomoon.io/)
* [rga to rgb](http://yolijn.com/convert-rgba-to-rgb)
* [circuidipty pelicam settings](http://www.circuidipity.com/pelican.html)
* [create pelican blog](http://chdoig.github.io/create-pelican-blog.html)
