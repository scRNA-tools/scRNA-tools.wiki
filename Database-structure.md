The scRNA-tools database is represented in different ways on disk and in memory in the scRNA-tools app. The following sections explain the differences between the two. Understanding of the details should not be required to make submissions or changes to the database using the app but may be needed for developers working on the app itself.

# On disk

The database is saved to disk as a series of TSV files in the `database/` directory. The structure of these files is similar to a traditional relational database but using plain text files makes it easier to record changes using `git`. The individual tables (files) and their fields are described below. Fields that are _italic_ are used as keys for joining tables. The relationships between the tables are shown in the following diagram. Arrows indicate one-to-many relationships and the fields used for matching are shown in _italic_.

[[img/database-disk.png]]

## Tables

### Tools (`tools.tsv`)

Describes individual tool entries.

* _Tool_ - Name of the tool.
* Platform - Programming platform used to create the tool (e.g. R, Python etc.).
* Code - URL giving the location of the tool source code. Usually a GitHub repository (or similar) but can be another website.
* Description - Longer description of the tool and what it does. Usually a sentence or two.
* License - Software license the source code is published under (e.g. GPL-3, MIT etc.).
* Added - Date the tool was added to the database (YYYY-MM-DD format).
* Updated - Date the tool entry was last updated (YYYY-MM-DD format).

### References (`references.tsv`)

Details for references (preprints and publications) associated with tools.

* _DOI_ - Digital Object Identifier for reference.
* arXiv - Whether the references is from arXiv (TRUE/FALSE)?
* Preprint - Whether the reference is a preprint (TRUE/FALSE)?
* Date - Publication date.
* Title - Reference title.

### Categories (`categories.tsv`)

Details of analysis tasks used to categories tools.

* _Category_ - Name of the category.
* Phase - Analysis phase associated with the category (as described in the scRNA-tools publication).
* Description - Longer description of the category.

### Repositories (`repositories.tsv`)

Software repositories associated with tools. Missing values are represented with `NA`s.

* _Tool_ - Name of the tool.
* Bioc - Associated Bioconductor repository name. 
* CRAN - Associated CRAN repository name.
* PyPI - Associated PyPI repository name.
* Conda - Associated Conda repository name.
* GitHub - Associated GitHub repository name.

### Ignored (`ignored.tsv`)

Repositories that have been incorrectly matched with a tool and should not be checked again.

* _Tool_ - Name of the tool.
* Type - Type of the repository (e.g. Bioc, CRAN, PyPI etc.).
* Name - Name of the repository.

### DOI index (`doi-idx.tsv`)

Mapping between tools and DOIs.

* _Tool_ - Name of the tool.
* _DOI_ - Digital Object Identifier for reference.

### Category index (`categories-idx.tsv`)

Mapping between tools and categories.

* _Tool_ - Name of the tool.
* _Category_ - Name of the category.

## Caches

The cache tables are not strictly part of the database but are used when making changes or building the website locally. They hold information that is updated frequently by external sources so is difficult to include in the database. They are not included in the `git` repository but are download and updated as needed.

### Packages cache (`packages-cache.tsv`)

The packages caches is a list of all the packages available in various software repositories.

* Repository - Repository ID (Name@Type format).
* Name - Name of the package in the repository.
* Type - Repository type (e.g. Bioc, CRAN, PyPI etc.)
* Added - Timestamp when the package was first added to the cache (YYYY-MM-DDTHH:MM:SSZ format).

### Citations cache (`citations-cache.tsv`)

Citations associated with tool references. The timestamp and delay are used to make updating citations more efficient when building the website locally during development. References that are cited more often will be checked more frequently and those that are not cited will not be checked as often. Becuase this is not stored in `git` all citations are checked during production builds of the website.

* _DOI_ - Digital Object Identifier for reference.
* Citations - Number of citations.
* Timestamp - Last time the number of citations for this reference was checked (YYYY-MM-DDTHH:MM:SSZ format).
* Delay - Number of days until the number of citations for this reference should be rechecked.

# In memory

When the database is loaded using the scRNA-tools app it is transformed into a list-based data structure. This structure makes it easier to manipulate and update the database. The database is sotres as a list with three items: _Tools_, _References_ and _Categories_ These are described in more detail below but overall the strucutre looks like this:

[[img/database-memory.png]]

## Tools

The _Tools_ item is the main part of the database and is a list of _sctool_ object. The _sctool_ is a simple S3 class used in the app for storing information about individual tools. It has the following structure:

* Tool (_character_) -  Name of the tool.
* Platform (_character_) - Programming platform used to create the tool (e.g. R, Python etc.).
* Code (_character_) - URL giving the location of the tool source code. Usually a GitHub repository (or similar) but can be another website.
* License (_character_) - Software license the source code is published under (e.g. GPL-3, MIT etc.).
* Description (_character_) - Longer description of the tool and what it does. Usually a sentence or two.
* DOIs (_character vector_) - Digital Object Identifiers for references.
* Repositories (_named character vector_) - Names are repository types (eg. "GitHub", "CRAN") and values are repositories for that type or _NA_ if unknown.
* Ignored (_character vector_) - Items have the Name@Type repository type where Type is the repository type and Name is the individual repository.
* Categories (_character vector_) - Categories associated with the tool. 
* Added (_date_) - Date the tool was added to the database.
* Updated (_date_) - Date the tool entry was last updated

## References

Information about references is stored as a _tibble_ with the following columns:

* DOI (_character_) - Digital Object Identifier for reference.
* arXiv (_logical_) -  Whether the references is from arXiv.
* Preprint (_logical_) - Whether the reference is a preprint.
* Date (_date_) - Publication date.
* Title (_character_) - Reference title.
* Citations (_numeric_) - Number of citations.
* Timestamp (_datetime_) - Last time the number of citations for this reference was checked.
* Delay (_numeric_) - Number of days until the number of citations for this reference should be rechecked.

## Categories

Information about categories is stores as a _tibble_ with the following columns:

* Category (_character_) - Name of the category.
* Phase (_character_) - Analysis phase associated with the category (as described in the scRNA-tools publication).
* Description (_character_) - Longer description of the category.
