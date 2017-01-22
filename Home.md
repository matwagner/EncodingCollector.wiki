Welcome to the Wiki of the EncodingCollector project!

EncodingCollector gathers code page, encoding, character set information from different data sources in order to create an XML database of character sets. This XML database can be used for processing by a machine, for example by using XSL transformations. A HTML, CSV and a version for database import are part of this project. There are actually about **600 character sets** with about **6000 aliases** listed.

The only purpose of this project is to get rid of the code page, encoding, character set stuff introduced in the sixties. This is a nerving concept. Use Unicode for your own projects! For this reason the GNU libiconv converter functions are incorporated in the XML database by name.

To really get rid of the code page, encoding and character set stuff the operating systems shouldn't use character sets like "EUC-JP" or "Windows-1252" any longer. They should switch to Unicode character sets. But this requires either a migration path or the parallel use of two character sets to deal with existing files.

The programming languages should switch to Unicode, too. Most of them can handle Unicode if the programs would use Unicode. But, many programs still use for example C `char` data type which induces the character set of the underlying operating system. So they are not really "Unicode-able" programs.

The alternatives of Unicode are:

  * UTF-8 \[[Unicode, Ch. 2.5](http://www.unicode.org/versions/latest/ch02.pdf#G13708)\], \[[Unicode, Ch. 3.9](http://www.unicode.org/versions/latest/ch03.pdf#G7404)\], \[[RFC 3629](http://www.ietf.org/rfc/rfc3629.txt)\], [ISO 10646, Annex D]  
    Full Unicode range, space-preserving transformation format but complicated processing with 1 to 6 bytes. Either with or without byte-order-mark (BOM). BOM is 0xEF 0xBB 0xBF.

  * UTF-16 \[[UTN 12](http://unicode.org/notes/tn12/tn12-1.html)\]  
    Full Unicode range, more space-consuming than UTF-8 transformation format but easier processing for there is only one surrogate. Assumed to be in platform endian byte order with 2 or 4 bytes. No byte-order-mark assumed.

  * UTF-16BE  
    Full Unicode range, more space-consuming than UTF-8 transformation format but easier processing for there is only one surrogate. Fixed to be in big endian byte order (high byte first) with 2 or 4 bytes. Byte-order-mark assumed. BOM is 0xFE 0xFF.

  * UTF-16LE  
    Full Unicode range, more space-consuming than UTF-8 transformation format but easier processing for there is only one surrogate. Fixed to be in little endian byte order (low byte first) with 2 or 4 bytes. Byte-order-mark assumed. BOM is 0xFF 0xFE.

  * UTF-16_OppositeEndian  
    Full Unicode range, more space-consuming than UTF-8 transformation format but easier processing for there is only one surrogate. Assumed to be in opposite endian byte order from the platform endianness with 2 or 4 bytes. Either with or without byte-order-mark.

  * UTF-32  \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting transformation format but easiest processing. Assumed to be in platform endian byte order with exactly 4 bytes. Either with or without byte-order-mark.

  * UTF-32BE \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting transformation format but easiest processing. Fixed to be in big endian byte order (highest significant byte first) with exactly 4 bytes. Byte-order-mark assumed. BOM is 0x00 0x00 0xFE 0xFF.

  * UTF-32LE \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting transformation format but easiest processing. Fixed to be in little endian byte order (lowest significant byte first) with exactly 4 bytes. Byte-order-mark assumed. BOM is 0xFF 0xFE 0x00 0x00.

  * UTF-32_OppositeEndian \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting transformation format but easiest processing. Assumed to be in opposite endian byte order from the platform endianness with exactly 4 bytes. Either with or without byte-order-mark.

  * UCS-2 \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
     Only basic multilingual plane (BMP) of Unicode, more space-consuming than UTF-8 transformation format set but easier processing. Assumed to be in platform endian byte order with exactly 2 bytes. No byte-order-mark assumed.

  * UCS-2BE \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Only basic multilingual plane (BMP) of Unicode, more space-consuming than UTF-8 transformation format but easier processing. Fixed to be in big endian byte order (high byte first) with exactly 2 bytes. Byte-order-mark assumed. BOM is 0xFE 0xFF.

  * UCS-2LE \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Only basic multilingual plane (BMP) of Unicode, more space-consuming than UTF-8 transformation format but easier processing. Fixed to be in little endian byte order (low byte first) with exactly 2 bytes. Byte-order-mark assumed. BOM is 0xFF 0xFE.

  * UCS-2_OppositeEndian \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Only basic multilingual plane (BMP) of Unicode, more space-consuming than UTF-8 transformation format but easier processing. Assumed to be in opposite endian byte order from the platform endianness with exactly 2 bytes. Either with or without byte-order-mark.

  * UCS-4 \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting coded character set but easiest processing identical to UTF-32. Assumed to be in platform endian byte order with exactly 4 bytes. Either with or without byte-order-mark.

  * UCS-4BE \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting coded character set but easiest processing identical to UTF-32BE. Fixed to be in big endian byte order (highest significant byte first) with exactly 4 bytes. Byte-order-mark assumed. BOM is 0x00 0x00 0xFE 0xFF.

  * UCS-4LE \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting coded character set but easiest processing identical to UTF-32LE. Fixed to be in little endian byte order (lowest significant byte first) with exactly 4 bytes. Byte-order-mark assumed. BOM is 0xFF 0xFE 0x00 0x00.

  * UCS-4_OppositeEndian \[[Unicode](http://www.unicode.org/versions/latest/)\], \[[ISO 10646](http://www.iso.org/iso/catalogue_detail.htm?csnumber=63182)\]  
    Full Unicode range, space-wasting coded character set but easiest processing identical to UTF-32_OppositeEndian. Assumed to be in opposite endian byte order from the platform endianness with exactly 4 bytes. Either with or without byte-order-mark.

  * UTF-EBCDIC \[[UTR 16](http://www.unicode.org/reports/tr16/)\]  
    Full Unicode range, space-preserving transformation format but complicated processing with 1 to 7 bytes similar to UTF-8. Either with or without byte-order-mark (EBCDIC-BOM). EBCDIC-BOM is 0xDD 0x73 0x66 0x73

Note that Unicode is based on 16 bit. UTF-8 is for compatibility.

The byte order marks are given in single bytes with increasing addresses.