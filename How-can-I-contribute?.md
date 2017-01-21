# Feel invited to contribute!

All the code page, encoding, character set stuff is hard to handle alone!

Actually, there is nothing to do in functionality of the EncodingCollector. The main work is to check the meta information and aliases of the character sets. To contribute follow these steps:

  1. Add or check the references  
     Edit `Reference.csv` and check the references you want to use or add your references. Is the link still all right? Please, use references to authorities like ISO, Unicode, ITU-T or national standard institutes and not individual persons.

  2. Add or check the meta information  
     Edit `Meta.xslx` and add or check all the columns. Assign an existing or add new character set identifier.  
Save the file and save it again as `Meta.csv`. This is being used by the EncodingCollector.

  3. Run the EncodingCollector  
     Start the EncodingCollector as described in [How can I run the EncodingCollector?].

  4. View the EncodingCollector output  
Open the `EncodingCollector.html` and check for "red" lines. They indicate an error.

  5. Edit exclusions  
If there are conflicts in alias names, you can solve this by editing `Exclusion.csv` in your favourite spreadsheet application. Add an entry there with the concrete alias name in doubt. Go to step 3 again.

  6. Run the HTML transformation  
Start the HTML transformation as described in [How can I run the EncodingCollector?].

  7. View the HTML output  
Open the `CharacterSetDatabase.html` in your favourite internet browser, find and check your entry. Is all the meta information all right? Are all the (generated) aliases all right? Do they have references? Note, that each alias must have at least one reference in order to have it output to `CharacterSetDatabase.csv`.

  8. Add more aliases  
If there are more aliases available that are not automatically generated, add new alias by editing `Alias.csv`.

  9. Add relations  
A relation is a link between an alias and a reference. Each alias must have a reference. You can add a relation by editing `Relation.csv`.

  10. Rerun the EncodingCollector
After finishing all edits, go back to step 3.