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

* [Generic Work Helper](https://github.com/ColmexBDCV/sufia-oai/blob/075553bc303e059acfaeb8076052f1fcb5fa9d14/app/helpers/generic_work_helper.rb#L14)

### Batch Import
* [Imports Controller](https://github.com/ColmexBDCV/sufia-oai/blob/1f6579b2857c283b76fe81667e8e0770298e59d0/app/controllers/imports_controller.rb#L64)

* [Import Model - update import configuration settings](https://github.com/ColmexBDCV/sufia-oai/blob/1f6579b2857c283b76fe81667e8e0770298e59d0/app/models/import.rb#L171)

* [Import Model - update import configuration settings](https://github.com/ColmexBDCV/sufia-oai/blob/1f6579b2857c283b76fe81667e8e0770298e59d0/app/models/import.rb#L179)

* [Configuration for Import Locations](https://github.com/ColmexBDCV/sufia-oai/blob/1f6579b2857c283b76fe81667e8e0770298e59d0/config/initializers/custom.rb)
  Configuración editada para que los entornos de desarrollo y prueba utilicen directorios en la aplicación Rails para importar 

* [Import Field Mapping](https://github.com/ColmexBDCV/sufia-oai/blob/1f6579b2857c283b76fe81667e8e0770298e59d0/app/models/import_field_mapping.rb#L4)

* [Import Item](https://github.com/ColmexBDCV/sufia-oai/blob/1f6579b2857c283b76fe81667e8e0770298e59d0/app/models/osul/import/item.rb#L143)

* [Batch Import Service](https://github.com/ColmexBDCV/sufia-oai/blob/1f6579b2857c283b76fe81667e8e0770298e59d0/app/services/batch_import_service.rb) 

* [Batch Import Service Spec](https://github.com/ColmexBDCV/sufia-oai/blob/29c63fd3d2a045f3737399ba35c92b83a271cbd0/spec/services/batch_import_service_spec.rb)

### OAI 

* [OAI Controller](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/app/controllers/api/v1/oai_controller.rb#L13)

* [OAI xml for creator field, add 'orcid' and 'cvu' metadata](https://github.com/ColmexBDCV/sufia-oai/blob/044c09dc7ff0767465aaf465dcb8690449669c3e/app/models/concerns/blacklight/document/dublin_core.rb#L33-L38) 

* [OAI xml, CONACYT requirement - orcid & cvu in creator:id](https://github.com/ColmexBDCV/sufia-oai/blob/autocomplete_db/app/models/concerns/blacklight/document/dublin_core.rb)

### Tests

* [OAI Feature Test](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/features/oai/oai_pmh_spec.rb)

* [Work Show Feature Test](https://github.com/ColmexBDCV/sufia-oai/blob/075553bc303e059acfaeb8076052f1fcb5fa9d14/spec/features/works/work_show_spec.rb)

* [Work Presenter Test](https://github.com/ColmexBDCV/sufia-oai/blob/075553bc303e059acfaeb8076052f1fcb5fa9d14/spec/presenters/sufia/work_show_presenter_spec.rb)

* [Work Metadata](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/models/concerns/work_metadata.rb#L9)

* [Work Form](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/forms/curation_concerns/generic_work_form_spec.rb#L23)

* [Rails Helper](https://github.com/ColmexBDCV/sufia-oai/blob/da0467560ef0e8df9959d3b18fa5fbdac2ca751e/spec/rails_helper.rb#L39-L46)
