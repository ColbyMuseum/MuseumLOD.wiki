# Messy Data
The data collected in this repository was largely cleaned in OpenRefine, an open-source tool that bills itself a "power tool for messy data." Like many museums of its size, the CCMA's collections data had been collated over many years, by many different hands, and in a variety of formats (from Excel sheets to custom DBs, and most recently to a commercially available collections management system). This data was pretty messy: it had more than a few mis-encoded characters, a variety of data interleaved into unrelated fields, and (sometimes repeated) keystroke errors from hand data entry. To wit:

![Encoding errors ahoy!](link) 

OpenRefine was a pretty natural choice:

* It ships with tools for mostly-painless correction of encoding errors and human-borne spelling/grammar/punctuation mistakes. 
* It supports reconciliation of fields to external sources (in our case, we wanted to map our materials field to the Getty Vocabulary Program's Art & Architecture Thesaurus). 
* Support for a variety of serialization formats, including CSV, JSON, and RDF.
* Every action taken on a data set is recorded in a list of undoable steps.
* A familiar interface that presents itself as a spreadsheet.

# Fixing encoding errors, punctuation, and spacing.

# Splitting Printer/Publisher info.

# Reconciling.

With the printers and publishers extracted into their own field, the next task was extracting possible entries from the AAT. In general, data in the "Material and Support" field of our collections database is text in English, structured as nouns strung together with prepositions or connective punctuation:

	Oil on canvas
	Ink on Paper
	Woodcut on Rives Paper Printer: Chip Elwell Ny Published By Peter Blum Edition, 
	Drypoint in black ink on ivory laid paper; third state (of five)
	Woodblock print

OpenRefine's "Split into several columns..." command allows for a field to be split into fields by an arbitrary regex separator. These separators can use boolean logic, we split the field into separate columns, splitting it by ";" or "," or "on" or "and" or "with." Since we wanted to remove the spaces as well, we turned this into `; |, | on | and | with | in | to `. 

This gave us a few fields with potential AAT entries:

 Media 1 | Media 2 | Media 3 | Media 4
--- | --- | --- | ---
Oil | Canvas |    |     
Ink | Paper |     |    
Woodcut | Rives Paper |     |     
Drypoint | black ink | ivory laid paper | third state (of five)
Woodblock print |     |     |         

If we pump these into a search of the AAT through their web portal, these are pretty good results:

![We matched "Oil," and others, but not "black ink," or state information](link)

Checking these against the search in the Getty's web portal, we got hits for "Oil," "Canvas," "Ink," "Paper," "Woodcut," "Drypoint," and "Woodblock print." But no matches for "Rives Paper," "black ink," "ivory laid paper," or "third state (of five)." Once we hooked up OpenRefine to reconcile.py, a local service for reconciling against the GVP, these matches can already be turned into AAT mappings:

# Serializing.
