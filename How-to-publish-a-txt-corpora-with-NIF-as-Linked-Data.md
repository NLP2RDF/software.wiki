We assume that you have a whole lot of txt files, which you want to annotate and publish as Linked Data:
http://www.grammararchive.org/txt/

## Expected Result

Each text has its own URI, e.g.  starting with http://www.grammararchive.org/resource/abbadie_kam1872

### Retrieve the plain text
```
curl -IL "Accept: plain/text" http://www.grammararchive.org/resource/abbadie_kam1872
HTTP/1.1 303 See Other
Location: http://www.grammararchive.org/txt/abbadie_kam1872.txt
```
### Retrieve the annotations in NIF RDF:

```
curl -I "Accept: application/rdf+xml" http://www.grammararchive.org/resource/abbadie_kam1872
HTTP/1.1 303 See Other
Location: http://www.grammararchive.org/rdf/abbadie_kam1872.rdf

```

```
curl http://www.grammararchive.org/rdf/abbadie_kam1872.rdf
```
should return something like:
```
@prefix nif: <http://persistence.uni-leipzig.org/nlp2rdf/ontologies/nif-core#> .
<http://www.grammararchive.org/resource/abbadie_kam1872#char=0,9115>
       rdf:type nif:RFC5147String , nif:Context ;
       nif:beginIndex "0" ;
       nif:endIndex "9115" ;
        # all chars als Object
       nif:isString """- 66

pommelés de la Celtibérie changeaient de robe quand ils étaient transportés .................<- 9115 chars total""" .

# just the page number
<http://www.grammararchive.org/resource/abbadie_kam1872#char=2,4>
     a rdf:type nif:RFC5147String .
     nif:beginIndex "2" ;
     nif:endIndex "4" ;
     nif:referenceContext <http://www.grammararchive.org/resource/abbadie_kam1872#char=0,9115> ;
# add your own annotations here, feel free to use whatever e.g. 
     myvocab:PageNumber ; 
     myvocab:pn "true"  ;
     myvocab:number "66"^^xsd:integer

```

