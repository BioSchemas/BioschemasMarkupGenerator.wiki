# Scripting Tool 

The Scripting Tool (generateBioschemasFiles.py) uses declarative descriptions of the Bioschemas profiles in conjunction with  additional information (Schema.org and Bioschemas types) to generate the files (JSON-Schema and JSON) required to allow the Web Application to support the users in creation of markup based on the Bioschemas profiles.

## Dependencies

Python Version 
3.6.8 

PyYAML
pip install pyyaml


ConfigFile.ini



`[Github]`
`url = https://github.com/BioSchemas/bioschemas.github.io/archive/master.zip`
`currentProfilesDirectoryPath = /bioschemas.github.io-master/_specifications/`
`currentTypesDirectoryPath = /bioschemas.github.io-master/_types/`
`draftProfilesDirectoryPath = /bioschemas.github.io-master/_devSpecs/`
`draftTypesDirectoryPath = /bioschemas.github.io-master/_devTypes/`

`[Bioschemas]`
`url = http://bio.sdo-bioschemas-227516.appspot.com/`

`[SchemaOrg]`
`url = https://schema.org/`


## How to Run


## Output

profiles / draft-profiles

tables / draft-tables


## Error Messages

error description - couldnt fetch descriptions not vital 

error jsonschema & error jsontable - fatal error that stopped the tool from creating the files for that profile

error addminimumdefintions - error in which the minimum versions of the profiles could not be added to the profile schema

