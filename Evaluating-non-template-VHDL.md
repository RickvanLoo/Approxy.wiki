TODO: Need more information

* Look for examples in legacy.go
* For instance `redoExternal()` analyses "XA_Config_V1_First_0000", which uses 5 other hierarchical VHDL files.  
* External "templates" are put in `template/external`
* Replace Entities with default Entity templates, ie:
```vhdl
entity {{.EntityName}} is
generic (word_size: integer:={{.BitSize}}); 
Port ( 
A : in  STD_LOGIC_VECTOR (word_size-1 downto 0);
B : in  STD_LOGIC_VECTOR (word_size-1 downto 0);
prod: out STD_LOGIC_VECTOR (word_size * 2 - 1 downto 0));
end {{.EntityName}};
```
* Change Architecture to work with the new Entity, keep functionality the same.
* Use ExternalMult Type