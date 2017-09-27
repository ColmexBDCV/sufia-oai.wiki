Necesitamos agregar varias propiedades nuevas a nuestras Obras Generales. El primero de ellos son los campos CVU y ORCID, que necesitamos agregar a los campos creador y colaborador en la respuesta 'Get Record' de la API OAI.

This entails modifying the model's metadata, the solr_document file that provides methods to get metadata from the Solr Document, the form that allows users to create and edit this metadata, the view files that display works and their metadata, the OAI xml response, and the tests that ensure all of these pieces are working correctly.

## Los archivos modificados 

### Catalog Controller (Blacklight)
* [Catalog Controller](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/controllers/catalog_controller.rb#L108)

### Form for Create and Edit

* [Generic Work Form](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/forms/curation_concerns/generic_work_form.rb#L20)

### Metadata in the model, and Solr Document, and method to get the data easily from Solr Document

* [Metadata Index Terms](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/models/concerns/metadata_index_terms.rb#L100-L102)

* [Work Metadata](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/models/concerns/work_metadata.rb#L86-L89)

* [Solr Document](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/models/solr_document.rb#L27)

### View changes to display the new metadata

* [Work Show Presenter](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/presenters/sufia/work_show_presenter.rb#L9)

### OAI 

* [OAI Controller](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/controllers/api/v1/oai_controller.rb#L13)

### Tests

* [OAI Feature test](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/features/oai/oai_pmh_spec.rb)

* [Work Metadata](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/models/concerns/work_metadata.rb#L9)

* [Work Form](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/forms/curation_concerns/generic_work_form_spec.rb#L23)

* [Rails Helper](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/rails_helper.rb#L39-L46)
