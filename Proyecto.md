Clases
org.fbcmd4j.Main
Clase principal la cual muestra el menú para la interacción con el usuario.

Variables

Logger logger Instancia de la clase de Log4j2.
String CONFIG_DIR Nombre de la carpeta de configuración.
String CONFIG_FILE Nombre del archivo de configuración.
Métodos

void main(String[] args) Método principal que se encarga de la interacción con el usuario.
void askToSaveFile(String fileName, ResponseList<Post> posts, Scanner scan) Método que pregunta al usuario si desea guardar los posts obtenidos así como la cantidad a guardar.
org.fbcmd4j.utils.Utils
Clase encargada de llevar a cabo la conexión con el API de Facebook.





![Diagrama de flujo](https://i.imgur.com/sk41Z4x.png)

Variables

Logger logger Instancia de la clase de Log4j2.
Métodos

Properties loadConfigFile(String folderName, String fileName Método que carga o inicializa las propiedades del archivo fbcmd4j.properties.
void configTokens(String folderName, String fileName, Properties props, Scanner scanner) Método encargado de obtener el 'acces_token' para permitir la conexión con Facebook.
void saveProperties(String folderName, String fileName, Properties props) Genera el archivo de configuración.
Facebook configFacebook(Properties props) Método que se encarga de inicializar la conexión con Facebook utilizando las propiedades dentro del archivo de configuración.
void printPost(Post p) Imprime la información de un Post.
void postStatus(String msg, Facebook fb) Publica un estado por parte del usuario en Facebook.
void postLink(String link, Facebook fb) Publica un link por parte del usuario en Facebook.
String savePostsToFile(String fileName, List<Post> posts) Guarda la información de los Posts dentro de un archivo de texto.