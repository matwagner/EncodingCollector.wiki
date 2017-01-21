# Feel invited to contribute!

All the code page, encoding, character set stuff is hard to handle alone!
-------------------------------------------------------------------------

Actually, there is nothing to do in functionality of the EncodingCollector. The main work is to check the meta information and aliases of the character sets. To contribute follow these steps:

  1. Add or check the references  
     Edit `Reference.csv` and check the references you want to use or add your new references. Is the link still alright? Please, prefer to use references to authorities like ISO, Unicode, Wikipedia (english), ITU-T or national standard institutes and not individual persons.

  2. Add or check the meta information  
     Edit `Meta.xslx` with your favourite spreadsheet application and add or check all the columns for your entry. Assign an existing or add a new character set identifier.  
Save the file and save it again as `Meta.csv`. The last one is being used by the EncodingCollector.

  3. Run the EncodingCollector  
     Start the EncodingCollector as described in [How can I run the EncodingCollector?][/How-can-I-run-the-EncodingCollector%3F].

  4. View the EncodingCollector output  
Open the `EncodingCollector.html` and check for "red" lines. They indicate an error.

  5. Optionally add exclusions  
If there are conflicts in alias names, you can solve this by editing `Exclusion.csv` in your favourite spreadsheet application. Add an entry there with the concrete alias name in doubt. Go to step 3 again.

  6. Run the HTML transformation  
Start the HTML transformation as described in [How can I run the EncodingCollector?][/How-can-I-run-the- EncodingCollector%3F].

  7. View the HTML output  
Open the `CharacterSetDatabase.html` in your favourite internet browser, find and check your entry. Is the meta information alright? Are all the (generated) aliases alright? Do they have references? Note, that each alias must have at least one reference in order to have it output to `CharacterSetDatabase.csv`. See also [How can I read the HTML output?][/How-can-I-read-the-HTML-output%3F].

  8. Optionally add more aliases  
If there are more aliases available that are not automatically generated, add new aliases by editing `Alias.csv`.

  9. Optionally add relations  
A relation is a link between an alias and a reference. Each alias must have a reference. You can add a relation for an certain alias by editing `Relation.csv` and adding an entry.

  10. Rerun the EncodingCollector  
After finishing all edits, go back to step 3.