Necesitamos agregar varias propiedades nuevas a nuestras Obras Generales. El primero de ellos son los campos CVU y ORCID, que necesitamos agregar a los campos creador y colaborador en la respuesta 'Get Record' de la API OAI.

Esto implica modificar los metadatos del modelo, el archivo solr_document que proporciona métodos para obtener metadatos del Documento Solr, el formulario que permite a los usuarios crear y editar estos metadatos, los archivos de vista que muestran los trabajos y sus metadatos, la respuesta xml de OAI y el pruebas que aseguran que todas estas piezas están funcionando correctamente.

## Los archivos modificados 

### Catalog Controller (Blacklight)
* [Catalog Controller](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/controllers/catalog_controller.rb#L108)

### Form para Create y Edit

* [Generic Work Form](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/forms/curation_concerns/generic_work_form.rb#L20)

### Metadatos en el modelo, y Documento Solr, y método para obtener los datos fácilmente del Documento Solr

* [Metadata Index Terms](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/models/concerns/metadata_index_terms.rb#L100-L102)

* [Work Metadata](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/models/concerns/work_metadata.rb#L86-L89)

* [Solr Document](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/models/solr_document.rb#L27)

### Ver cambios para mostrar los nuevos metadatos

* [Work Show Presenter](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/presenters/sufia/work_show_presenter.rb#L9)

### OAI 

* [OAI Controller](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/controllers/api/v1/oai_controller.rb#L13)

### Tests

* [OAI Feature test](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/features/oai/oai_pmh_spec.rb)

* [Work Metadata](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/models/concerns/work_metadata.rb#L9)

* [Work Form](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/forms/curation_concerns/generic_work_form_spec.rb#L23)

* [Rails Helper](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/rails_helper.rb#L39-L46)
