The HTML output of the character set database `CharacterSetDatabase.html` requires a little explanatation. The HTML output is organized like a table. The table of character sets has the following columns:

  1. No.  
This is the unique number of the character set as assigned by the EncodingCollector. Actually, the number isn't uniquely assigned.

  2. Official Name  
The boldface name is the preferred MIME name or an assigned name which should be used in MIME contexts like emails or web pages. Under the official name comes the identifier of the character set which can be used in programming languages.

  3. Description  
The description column of the character set contains a number of informations.  
    * First of all the **year** of the first appearance (publication year). Actually, most of the character sets have their registration year at an authority assigned.  
    * The **description** from EncodingCollector  
    * The **IANA** source text
    * The **IBMCP** aka IBM code page description for each code page number
    * The **IBMCCS** aka IBM coded character set description for each coded character set number
    * The **MS** aka Microsoft code page description
    * The **ICU** name of the character set
    * The **Wiki** aka Wikipedia link

  4. Standard  
The standard which defined the character set.

  5. Platform
The platform to which this character set is assigned. This can be an operating system, a programming language or even "any" for platform independent character sets.

  6. Language
The language to which this character set is assigned. The languages are very roughly. For example the language "cyrillic" incorporates russian and greek cyrillic. The exception are the CJKVT languages aka chinese, japanese, korean, vietnamese and thai which have assigned directly.
