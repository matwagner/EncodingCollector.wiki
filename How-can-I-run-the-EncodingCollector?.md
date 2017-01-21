Follow these steps for a complete run of EncodingCollector:

  1. Edit parameters  
     There are two versions of the parameters. The first one `EncodingCollector.local.csv` takes the data sources from the `Archive` subdirectory. The other one `EncodingCollector.remote.csv` takes the data sources directly from the internet.  
If you have installed GNU libiconv 1.14 in a directory beside EncodingCollector there is nothing more to do.  
Otherwise edit `EncodingCollector.local.csv` and `EncodingCollector.remote.csv` and adjust the entry for `libiconv_path`.

  2. Run the collector  
     On the command line start the local version:  
  
     `RunEncodingCollector.bat local` on Windows resp.  
     `RunEncodingCollector.sh local` on Unixes and Mac OS X  
  
     or for the remote version:  
  
     `RunEncodingCollector.bat remote` on Windows resp.  
     `RunEncodingCollector.sh remote` on Unixes and Mac OS X
  
     This generates the single output file `CharacterSetDatabase.xml` with the character set information. The file is according to the XML scheme `CharacterSetDatabase.xsd`.  

  3. Run the HTML transformation  
     On the command line start:  
  
     `RunDatabase2Html.bat local` on Windows resp.  
     `RunDatabase2Html.sh local` on Unixes and Mac OS X
  
     This produces the output file `CharacterSetDatabase.html` which can be browsed with your favourite internet browser.

  4. Run the CSV transformation  
     On the command line start:  
  
     `RunDatabase2Csv.bat local` on Windows resp.  
     `RunDatabase2Csv.sh local` on Unixes and Mac OS X
  
     This produces the output file `CharacterSetDatabase.csv` which can viewed with a spreadsheet application.

  5. Run the database import transformation  
     On the command line start:  
  
     `RunDatabase2Db.bat local` on Windows resp.  
     `RunDatabase2Db.sh local` on Unixes and Mac OS X
  
     This produces the output file `CharacterSetDatabase.import.xml` which is the starting point for an import into a relational database management system (RDBMS).