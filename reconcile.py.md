# Reconciling Data to the GVP

One simple step towards representing collections data as Linked Open Data is to simply release flat data with fields mapped to an authority like the Getty Vocabulary Program. Even if these mappings are not expressed URIs (i.e., http://vocab.getty.edu/aat/XXXX), expressing them as easily-parseable text data strikes a balance between machine- and human-legibility. While many collections management systems natively support mapping to the Getty's ULAN and AAT, this support is often inelegant, or only available at the time of data input. Nor do many institutions have staff available to support audits of an extra database field that is literally derived from another field. 

# reconcile.py for arbitrary material descriptions
reconcile.py establishes an HTTP service that offers reconciliation of arbitrary human-legible material descriptions to the AAT. After pointing OpenRefine at the service's URL, it queries the Getty's SPARQL endpoint to find possible matches to a given term.  

When approached as a parsing problem, our data's material description field can be described as a series of nouns (sometimes paired with adjectives) that are separated by prepositions.  

  