The EncodingCollector gathers information from different data sources, parses them and creates a single XML character set database file. To do this, the EncodingCollector requires a little help which is located in a number of CSV files, that have to be edited manually.

The data sources in order of processing are:

1. IANA character sets

2. GNU libiconv encodings

3. ICU converter list

4. Java itself

5. Microsoft code page list

6. IBM code page list

7. IBM coded character set list

The EncodingCollector is a 3700 lines PHP script. It parses all these data sources and creates an internal structure of character sets, aliases and references. To do this, the EncodingCollector requires some help files which are of CSV format. The help files must be edited manually.

The help files are:

1. `Meta.xlsx` (`Meta.csv`)  
   Assigns of the first alias of a data source to a character set. Additonally it contains meta information that is attached to the character set.

2. `Exclusion.csv`  
   Unfortunately, the aliases provided by the data sources are not uniquely assigned to a character set. In this file one can exclude certain aliases from certain character sets.

3. `Alias.csv`  
   With this file one can add more aliases to a character set.

4. `Reference.csv`  
   All aliases have to be related to an "official" reference. The known references are stored in this file.

5. `Relation.csv`  
   In order to have each alias related to a reference, aliases that don't have a reference from the data sources can be related to a reference in this file.

The result of the EncodingCollector is a single XML file named `CharacterSetDatabase.xml`. The XML database has only 4 elements (except the root element).

1. `CharacterSet`  
   The main element for the character sets with all meta information.

2. `Alias`  
   One or more alias elements are located under a character set. Aliases are treated as case sensitive. An uppercased and a simplified version without special characters of them are created by the EncodingCollector.

3. `Relation`  
   Each alias has one or more relations to a reference.

4. `Reference`  
   The reference is simply a bibliographic entry.

The resulting XML character set database can be further processed using XSLT. The builtin XSLT processor of PHP is being used. There are currently 3 XSL style sheets that produce output for different purposes:

1. `CharacterSetDatabase2Html.xsl`  
   Transforms the XML character set database into HTML for browsing.

2. `CharacterSetDatabase2Csv.xsl`  
   Transforms the XML character set database into CSV in a denormalized way. The starting point is a relation of an alias with all alias and character set information in separate columns. This format is suitable for filtering certain aspects.

3. `CharacterSetDatabase2Db.xsl`  
   Transforms the XML character set database into XML suitable for database import.
