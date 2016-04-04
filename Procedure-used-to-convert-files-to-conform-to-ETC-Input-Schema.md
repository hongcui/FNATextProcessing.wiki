Files in the initial commit are from Jstore which follow a different schema. The content of the files are changed to conform to ETC Input schema. 

Following are the changes made to the content:
* meta element is added to the content. All the author element content were concatenated, put in one author tag and moved to meta.
* taxon names like family_name, genus_name, etc are renamed to taxon_name with rank attribute with value family, genus, etc. Attribute authority is added to the tags and the value is taken from tags like family_authority, genus_authority, etc. The value for authority is set to "unknown" if corresponding tag is not available. A date attribute is also added to the taxon_name tags.
* type Attribute is added to the description tags. The value of type is set to morphology.
* elevation is renamed to description with type attribute set elevation.
* habitat is renamed to description with type attribute set habitat.
* phenology and phenology_fruiting tags are renamed to description with type attribute set phenology.
* global_distribution, ca_distribution, us_distribution, introduced tags were renamed to description with type attribute set distribution.
* TaxonIdentification is renamed to taxon_identification, the attribute 'Status' is changed to be in lowercase.
* invalid_name, past_name, common_name are renamed to other_name with attribute type set to invalid_name, past_name and common_name respectively.
* etymology is renamed to other_info_on_name with type attribute to set to etymology.
* statement tag is renamed to description with type attribute set to morphology.
* conservation, infra_taxa, number_of_infrataxa, illustrated, endemic, weedy, key_discussion are renamed to discussion.
* key_heading is renamed to key_head.
* some tags (text, habitat_info, phenology_info, conserved_name, reference_discussion) that contained duplicate content are removed.
* tags are finally reordered to conform to the schema.
* heading attribute in references tag is removed.
* empty tags (with no text) are removed.
* taxon_name tags were added to ACCEPTED taxon_identification to have complete hierarchy of taxon names [family, tribe, genus, species...]. taxon_hierarchy tag is added to all the taxon_identification tags.