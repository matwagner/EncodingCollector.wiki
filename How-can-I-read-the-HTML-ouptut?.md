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
The language to which this character set is assigned. The languages are very roughly. For example the language "cyrillic" incorporates russian and greek cyrillic. The exception are the CJKVT languages aka chinese, japanese, korean, vietnamese and thai which are assigned directly.

  7. Aliases  
List of aliases for the character set.

  8. IANA  
Indicates by an "X" that IANA knows this alias.

  9. ICONV  
Indicates by an "X" that GNU libiconv knows this alias.

  10. ICU  
Indicates by an "X" that IBM ICU knows this alias.

  11. JAVA  
Indicates by an "X" that Oracle Java knows this alias.

  12. MS  
Contains the code page number from Microsoft.

  13. IBMCP  
Contains the code page number from IBM.

  14. IBMCCS  
Contains the coded character set number from IBM. This doesn't match always with the IBM code page number.

  15. References  
Contains the list of references for this alias.

  16. Domain  
The domain can either be ascii iff the latin letters and the digits are located where US-ASCII has them.

  17. Type  
The type specifies the width of a character set. There are only the following types allowed:  
    * fixed7 The character set uses only fixed length 7 bit codes.
    * fixed8 The character set uses only fixed length 8 bit codes.
    * fixed16 The character set uses only fixed length 16 bit codes.
    * fixed32 The character set uses only fixed length 32 bit codes.
    * varing7 The character set uses only varying length 7 bit codes.
    * varing8 The character set uses only varying length 8 bit codes.
    * varing16 The character set uses only varying length 16 bit codes.

  18. \#Min  
Minimum number of bytes used by the character set. Corresponds to Type column.

  19. \#Max  
Maximum number of bytes used by the character set. Corresponds to Type column.

  20. Repl.  
Specifies the replacement character in the character set.

  21. NFC  
Indicates that the characters in the set produces Unicode Normalization From Compatible (NFC).

  22. BIDI  
Indicates that the character set uses bidirectional codes (see arabic and hebrew).

  23. Functions  
List of converter function names from GNU libiconv for the character set.

  24. MIBenum  
Contains the Man In Black number for the character set.

  25. PCL5  
Contains the Hewlett-Packard Printer Control Language code as of version 5.

  26. ISO-IR  
Contains the number of the ISO International Register (ISO-IR) entry for the character set.

  27. Java Library  
Contains the name of the Oracle Java library which has the converter class for the character set.

Last but not least there is table with the references used. It is self-explaining.