##<a href="#table">**Table**</a>  
###<a href="#table-functions">**Functions**</a>  
**SplitColumnNames**  (_table_ as table)  
Renames all camelCased and PascalCased columns with <code>SplitCamelCase</code>
* *Example:* <code> Utils\[SplitColumnNames\](MyTable) </code>
  
---
##<a href="#text">**Text**</a>  
###<a href="#text-values">**Values**</a>  
**Alphabet**  
*Description:* All letters of the alphabet as a text string  

###<a href="#text-functions">**Functions**</a>  
**IsUpperCase** (_text_ as nullable text)  
Checks if all text characters are upper case. Returns false if any special characters exist
* *Example:* <code> Utils\[IsUpperCase\]("TRUE") </code>

**SplitCamelCase** (_text_ as text)  
Separates camelCased and PascalCased words with spaces  
* *Example:* <code> Utils\[SplitCamelCase\]("PowerQuery TotallyRocks") = "Power Query Totally Rocks" </code>

**SplitColumnNames**  (_table_ as table)  
Renames all camelCased and PascalCased columns with <code>SplitCamelCase</code>

**SplitColumnText** (_table_ as table, _columnNames_ as list)  
Runs <code>SplitCamelCase</code> on all specified columns, replacing values like "SomeValue" with "Some Value"  
* *Example:* <code> Utils\[SplitColumnText\](MyTable, {"Column1", "Column2"}) </code>
