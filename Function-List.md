##<a href="#text">**Text**</a>  
###<a href="#text-values">**Values**</a>  
**Alphabet**  
*Description:* All letters of the alphabet as a text string  

###<a href="#text-functions">**Functions**</a>  
**SplitCamelCase**  
Separates camelCased and PascalCased words with spaces  
* *Example:* <code> Utils\[SplitCamelCase\]("PowerQuery TotallyRocks") = "Power Query Totally Rocks" </code>

**SplitColumnNames**  
Renames all camelCased and PascalCased columns with <code>SplitCamelCase</code>

**SplitColumnText**  
Runs <code>SplitCamelCase</code> on all specified columns, replacing values like "SomeValue" with "Some Value"  
* *Signature:* (table as table, columnNames as list)  
* *Example:* <code> Utils\[SplitColumnText\](MyTable, {"Column1", "Column2"}) </code>

**IsUpperCase**  
Checks if all text characters are upper case. Returns false if any special characters exist
* *Signature:* (text as nullable text)  
* *Example:* <code> Utils\[IsUpperCase\]("TRUE") </code>
