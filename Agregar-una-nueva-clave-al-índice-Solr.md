#### Agregar datos a su documento de Solr

A veces es posible que desee almacenar tipos especiales de datos en su Índice de Solr: los resultados de los cálculos, RDF :: URI, o simplemente las propiedades de los objetos que aún no tiene en él.

Un método común para hacer esto es escribir una nueva clase de indexador que herede del Indexador que usa su aplicación, sobrescribir el método generate_solr_document y usar super.tap dentro de ese para agregar su propio par de clave-valor.


Aquí hay un ejemplo simple; la API OAI necesitaba poder devolver la visibilidad de los objetos bajo una propiedad específica, por lo que la almacenamos en Solr de la siguiente manera:

```ruby
class OAIIndexer < Sufia::WorkIndexer
  def generate_solr_document
    super.tap do |solr_doc|
      solr_doc[Solrizer.solr_name("access", :stored_searchable)] = object.visibility
    end
  end
end
```

Y luego lo usé así en el xml que devuelve la API:

```ruby
  # inside an instance of the solr_doc, if we have a property called :access, call add_access_rights with it
  if field == :access
            add_access_rights(field, v, xml)
  end
  
  def add_access_rights(field, v, xml)
    value = ""
    if v == "restricted"
      value = "restrictedAccess"
    elsif v == "open"
      value = "openAccess"
    elsif v == "embargoed"
      value = "embargoedAccess"
    else
      value = "closedAccess"
    end

    xml.tag! "dc:rights", "info:eu-repo/semantics/#{value}"
  end
```

Pero también puede escribir un método en su indexador para generar los resultados que desea almacenar con su nueva clave. Por ejemplo:

```ruby
  class OAIIndexer < Sufia::WorkIndexer
    def generate_solr_document
      super.tap do |solr_doc|
        solr_doc[Solrizer.solr_name("access", :stored_searchable)] = new_data
      end
    end

    private

      def new_data
        1 + 1
      end
  end
```





