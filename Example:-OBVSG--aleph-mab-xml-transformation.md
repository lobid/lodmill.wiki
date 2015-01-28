# Setup
Follow the [project's setup prerequisites](https://github.com/lobid/lodmill#setup) to just make sure to have the proper *java* and *maven* installed. Then 

    git clone https://github.com/lobid/lodmill.git; cd lodmill/lodmill-rd; sh install-dependencies.sh; cd doc/scripts/obvsg

Now have a look at *obvsg-to-lobidRdf.flux* where the transformation workflow is defined. Adjust the input path of your *aleph-mab-xml source file*. Then start the transformation with:

    bash startObvsg2lobidRdf.sh

The transformed files should be written to *tmp/AC/* as N-Triples.



