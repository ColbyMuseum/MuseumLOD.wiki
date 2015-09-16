# Messy Data
The data collected in this repository has been cleaned in [OpenRefine](http://openrefine.org), an open-source tool that bills itself a "powerful tool for working with messy data." OpenRefine let us rapidly move from messy data to a modular workflow for cleaning data, making mistakes, undoing them, and then taking different steps as we got to know the eccentricities of this data. At the end of the process, we had clean data, but more crucially, we had steps that could be scripted or coded into a mostly-unattended process.

Like many museums of its size, the CCMA's [collections data](http://www.colby.edu/museum/?s) had been collated over many years, by many different hands, and in a variety of formats (from Excel sheets to a custom databases, and most recently to a commercial collections management system). This data was pretty messy: it had more than a few mis-encoded characters, a variety of data interleaved into unrelated fields (primarily printer, publisher, and state information in the "Media" field), and keystroke errors from data entry by hand. To wit:

![Encoding errors ahoy!](link) 

OpenRefine was a pretty natural choice:

* It ships with tools for mostly-painless correction of encoding errors and human spelling/grammar/punctuation mistakes. 
* It supports reconciliation of fields to external sources (in our case, we wanted to map our materials field to the Getty Vocabulary Program's Art & Architecture Thesaurus). 
* Support for a variety of serialization formats, including CSV, JSON, and RDF.
* Every action taken on a data set is recorded in a list of undoable steps.
* A familiar interface that presents itself as a spreadsheet.

# Fixing encoding errors, punctuation, and spacing.

Looking at the data exported from our database, we had mis-encoded characters, misspelled words, repeated whitespace characters, and various capitalization schemes:

![Encoding errors, misspellings, repeated whitespace, capitalization errors](link)

After we deployed [OpenRefine](http://openrefine.org), most of these problems were pretty easy to detect. Whitespace and capitalization issues were already covered by OpenRefine's list of "Common transforms": 

![OpenRefine's "Common Transforms" menu](link)

Encoding errors and misspellings were where OpenRefine really began to shine. OpenRefine lets users define nearly any facet they choose, and offers a "Unicode char-code facet" under its "Custom Facets" menu:

![OpenRefine's "Unicode char-code facet"](link)

As you can see from this image, the character code facet does not tell the user directly if there are encoding errors. For example, in our dataset `é` rendered as `√©`, which for certain objects might actually be the intended character. But for [this Whistler object](http://www.colby.edu/museum/?s=%20whistler&obj=/Obj562?sid=335&x=12199), the material description `Etching in black ink on dark yellow Japanese paper laid down on off-white wove paper (chine coll√©); fourth state (of seven)` should clearly be `chine collé`. This is registered by the char-code facet as a character far out of the range of the others:

![Char-code facet for '√©'](link)

As our collections data is stored entirely in roman characters, this will generally mean that out-of-range character codes are mis-encoded. In the first phase of this project, we then replaced these characters by hand, but future phases use these language and character constraints to replace these characters automatically.

For misspellings, we used OpenRefine's clustering to group entires with similar "fingerprints" (i.e., a selectable hashing function) and mass-edit these entires into tidy, normalized groups:

![Clustering in OpenRefine](link)   

# Splitting Printer/Publisher info.

We were fortunate to find that some of our works on paper that were printed carried information about their printers and publishers. This data had been interleaved into the "Media and Support" field with a simple scheme of "Printer:" and/or "Published by" tacked onto the end of the material description. We split this column, first using a separator of " Printer: ", and then again with a separator of "Published by ", which gave us three columns:

Media 1 | Media 2 | Media 3

   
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

![Selecting reconciliation candiadtes.](link)

These results still need to be confirmed by a human, either by clicking the single check-mark to confirm the candidate for just this entry, or by clicking the double check-marks to confirm this candidate for all entries. After going through the dataset a few times to correct and ammend media entries so that they match AAT entries in the Getty Vocabs, this dataset is pretty clean and ready to be released.

# Serializing.

Having decided at the beginning of the project that our first release would be as JSON and CSV, the final step was making the columns take the correct field names and export. OpenRefine made this process impossibly easy by natively supporting CSV exports (including with proper escaping of fields with commas!) and supporting JSON as a "template export."

![Template exporting lets us spit out data as JSON](link)

This data is ready to be released!

For more information about the Colby College Museum of Art dataset, check out the rest of the wiki:

* [Our workflow for data releases](https://github.com/ColbyMuseum/MuseumLOD/wiki/Colby-College-Museum-of-Art-Linked-Open-Data-Workflow) and a projected workflow for efficiently transforming this data into Linked Open Data.
* [Our goals for using Linked Open Data](https://github.com/ColbyMuseum/MuseumLOD/wiki/Linked-Open-Data-for-Academic-Museums) at the Colby College Museum of Art.
* [Documentation for reconcile.py](https://github.com/ColbyMuseum/MuseumLOD/wiki/reconcile.py), a simple tool for reconciling material descriptions to the Getty Vocabulary Program.
