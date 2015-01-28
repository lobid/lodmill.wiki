# Setup
Follow the [project's setup prerequisites](https://github.com/lobid/lodmill#setup) to just make sure to have the proper *java* and *maven* installed.

Then 

    git clone https://github.com/lobid/lodmill.git; cd lodmill/lodmill-rd; sh install-dependencies.sh; cd doc/scripts/obvsg

Now have a look at *obsvg-to-lobidRdf.flux* where the transformation workflow is defined. Adjust the input path of your aleph-mab-xml file. Then start the transformation with:

    bash startObsvg2lobidRdf.sh

The transformed files should reside in the *tmp/AC* directory as N-Triples.



