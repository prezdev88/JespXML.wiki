# ********Escritura de un XML********

### Código XML que vamos a generar

````XML
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<biblioteca>
    <libro paginas="1381">
        <titulo>Cómo programar en java 7ma edición</titulo>
        <autor>Deitel</autor>
    </libro>
    <libro paginas="404">
        <titulo>Introducción a la programación con Python 3</titulo>
        <autor>
            <nombre>Andres Marzal Varó</nombre>
            <nombre>Isabel García Luengo</nombre>
            <nombre>Pedro García Sevilla</nombre>
        </autor>
    </libro>
</biblioteca>
````


### Manera Tradicional
````Java
import cl.jespxml.JespXML;
import cl.jespxml.modelo.Atributo;
import cl.jespxml.modelo.Tag;
import java.io.IOException;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.xml.parsers.ParserConfigurationException;
import javax.xml.transform.TransformerException;

public class EscrituraTradicional {

    public static void main(String[] args) {
        // Nombre del archivo
        JespXML xml = new JespXML("tradicional.xml");

        // Creamos el Tag raíz llamado biblioteca
        Tag biblioteca = new Tag("biblioteca");

        // Creamos los tags necesarios para el primer libro
        Tag libro = new Tag("libro");
        Tag titulo = new Tag("titulo");
        Tag autor = new Tag("autor");

        // Añadimos el atributo paginas al libro
        libro.addAtributo(new Atributo("paginas", "1381"));

        // Datos del libro
        titulo.setContenido("Cómo programar en java 7ma edición");
        autor.setContenido("Deitel");

        // Ponemos los datos del libro como tags hijos
        libro.addTagHijo(titulo);
        libro.addTagHijo(autor);

        // Añadimos el libro a la biblioteca
        biblioteca.addTagHijo(libro);

        // Creamos los tags necesarios para el segundo libro
        libro = new Tag("libro");
        titulo = new Tag("titulo");
        autor = new Tag("autor");
        Tag nombre1 = new Tag("nombre");
        Tag nombre2 = new Tag("nombre");
        Tag nombre3 = new Tag("nombre");

        // Añadimos el atributo paginas al libro
        libro.addAtributo(new Atributo("paginas", "404"));

        // Datos del libro
        titulo.setContenido("Introducción a la programación con Python 3");
        nombre1.setContenido("Andres Marzal Varó");
        nombre2.setContenido("Isabel García Luengo");
        nombre3.setContenido("Pedro García Sevilla");

        // Añadimos los nombres de los autores al Tag autor
        autor.addTagHijo(nombre1);
        autor.addTagHijo(nombre2);
        autor.addTagHijo(nombre3);

        // Ponemos los datos del libro como tags hijos
        libro.addTagHijo(titulo);
        libro.addTagHijo(autor);

        // Añadimos el atributo paginas al libro
        biblioteca.addTagHijo(libro);

        try {
            // Escribimos el XML
            xml.escribirXML(biblioteca);
        } catch (ParserConfigurationException ex) {
            Logger.getLogger(EscrituraTradicional.class.getName()).log(Level.SEVERE, null, ex);
        } catch (TransformerException ex) {
            Logger.getLogger(EscrituraTradicional.class.getName()).log(Level.SEVERE, null, ex);
        } catch (IOException ex) {
            Logger.getLogger(EscrituraTradicional.class.getName()).log(Level.SEVERE, null, ex);
        }

    }
}
````

### Manera simplificada (Desde versión 1.3)
````Java
import cl.jespxml.JespXML;
import cl.jespxml.modelo.Atributo;
import cl.jespxml.modelo.Tag;
import java.io.IOException;
import java.util.logging.Level;
import java.util.logging.Logger;
import javax.xml.parsers.ParserConfigurationException;
import javax.xml.transform.TransformerException;

public class EscrituraSimplificada {

    public static void main(String[] args) {
        JespXML xml = new JespXML("simplificada.xml");

        try {
            xml.escribirXML(new Tag("biblioteca")
                    .addTagHijo(new Tag("libro")
                            .addAtributo(new Atributo("paginas", 1381))
                            .addTagHijo(new Tag("titulo")
                                    .setContenido("Cómo programar en java 7ma edición"))
                            .addTagHijo(new Tag("autor")
                                    .setContenido("Deitel")))
                    .addTagHijo(new Tag("libro")
                            .addAtributo(new Atributo("paginas", 404))
                            .addTagHijo(new Tag("titulo")
                                    .setContenido("Introducción a la programación con Python 3"))
                            .addTagHijo(new Tag("autor")
                                    .addTagHijo(new Tag("nombre").setContenido("Andres Marzal Varó"))
                                    .addTagHijo(new Tag("nombre").setContenido("Isabel García Luengo"))
                                    .addTagHijo(new Tag("nombre").setContenido("Pedro García Sevilla")))));
        } catch (ParserConfigurationException ex) {
            Logger.getLogger(EscrituraSimplificada.class.getName()).log(Level.SEVERE, null, ex);
        } catch (TransformerException ex) {
            Logger.getLogger(EscrituraSimplificada.class.getName()).log(Level.SEVERE, null, ex);
        } catch (IOException ex) {
            Logger.getLogger(EscrituraSimplificada.class.getName()).log(Level.SEVERE, null, ex);
        }
    }
}
````