- [IETF](https://www.ietf.org/)
  - A este se puede llegar por [The official home of RFCs](https://www.rfc-editor.org/) seleccionar _For Authors_ / _RFC Publication Process_ I-D Author Resources
  - The interactive tools
  - [Author Tools web service](https://authors.ietf.org/en/author-tools-web-service)
    - Author Tools web service
      - https://authors.ietf.org/en/author-tools-web-service
      - Herramientas
        - xml2rfc,
        - kramdown-rfc,
        - id2xml,
        - idnits
        - and other tools.
      - Proceso:
        - The service accepts files in a number of different formats and automatically chains tools as needed to perform the chosen task.
        - accept a Markdown file and generate an EPUB
          - running kramdown-rfc to generate the RFCXML
          - running xml2rfc to generate the EPUB.

  - [Create a new repository using the template](https://github.com/martinthomson/internet-draft-template)
    - Este tiene el "draft-todo-yourname-protocol.md" que inicia un markdown el mismo está en formato formato kramdown-rfc
    - wget https://github.com/martinthomson/internet-draft-template/blob/main/draft-todo-yourname-protocol.md

  - Como ejecutar
    - Pasar de md a xml
      - <code>kramdown-rfc2629 or.md > or.xml</code>
    - Pasar de xml a otro tipo
      - xml2rfc or.xml --html
      - <code>xml2rfc ar.xml --text</code>

  - Herramientas
    - rfcstrip
      - Este no extrajo nada del rfc6749
      - Sobre la de github: Entendido, esa versión específica de Martin Björklund (mbj4668) es diferente a la herramienta de limpieza de texto genérica. Este rfcstrip es una herramienta técnica especializada para extraer componentes de código (especialmente módulos YANG y módulos SMIv2) que están embebidos dentro de los RFCs y borradores de Internet (Internet Drafts).
      - https://github.com/mbj4668/rfcstrip
      - Instalación
        - git clone https://github.com/mbj4668/rfcstrip.git
        - cd rfcstrip
        - chmod +x rfcstrip
        - sudo cp rfcstrip /usr/local/bin/
      - uso
        - ./rfcstrip rfc6749.txt
          - Esto genera archivos con lo extraído.

    - ban
      - https://github.com/ietf-tools/bap
      - Requisitos
        - gcc
          - gcc --version
        - make
          - make --version
      - instalación
        - Git Bash es una gran opción porque ya incluye un entorno tipo Unix (basado en MSYS2), lo que facilita mucho las cosas. Sin embargo, Git Bash no incluye gcc ni make por defecto (solo trae las herramientas básicas de Git).
        - which gcc
        - which make
        - https://sourceforge.net/projects/ezwinports/files/
        - make-4.4.1-without-guile-w32-bin.zip
        - Descomprimirlo y copiar el make.exe que está en el bin a C:\Program Files\Git\usr\bin
        - gcc
          - Nota: Seguirás necesitando un compilador (gcc). Si ya tienes instalado Visual Studio (el grande, no Code), puedes usar su compilador, pero es más complejo de configurar en Git Bash.
        - git clone git@github.com:ietf-tools/bap.git
        - ir a cd bap
        - Compilar desde herramienta de VS "Developer Command Prompt"
          - cl bap.c

git clone https://github.com/ietf-tools/bap.git
cd bap

en power shell

Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))

Paso Final: Instalar herramientas y compilar BAP
en bash como administrador
choco install make mingw winflexbison -y

Compila BAP: Ahora ve a la carpeta donde clonaste el repositorio de BAP y ejecuta:

# Generar el archivo de configuración (si no existe)

./configure

# Compilar el ejecutable

make

Error
$ make
yacc -d -v parser.y
process_begin: CreateProcess(NULL, yacc -d -v parser.y, ...) failed.
make (e=2): El sistema no puede encontrar el archivo especificado.
make: \*\*\* [<builtin>: parser.c] Error 2

Sol:
choco install winflexbison -y

choco install winflexbison --yacc --flex -y

make

error:

$ make
yacc -d -v parser.y
process_begin: CreateProcess(NULL, yacc -d -v parser.y, ...) failed.
make (e=2): El sistema no puede encontrar el archivo especificado.
make: \*\*\* [<builtin>: parser.c] Error 2

solucion
Get-ChildItem -Path C:\ProgramData\chocolatey\lib\winflexbison -Filter "win_yacc.exe" -Recurse
choco install winflexbison --force --yacc --flex

    		- En linea:
    			- https://author-tools.ietf.org/abnf
    			- poner el rfc6749

choco uninstall winflexbison -y
choco install winflexbison --yacc --flex -y --force
Get-Command yacc, flex, win_yacc, win_flex -ErrorAction SilentlyContinue | Select-Object Name, Source

1. Descarga el archivo faltante
   Para que no tengas que descargar todo el paquete, aquí tienes el enlace directo al repositorio oficial:

Descarga el ZIP: win_flex_bison-2.5.25.zip.

- https://github.com/lexxmark/winflexbison/releases
- descargar y descomprimir win_flex_bison-2.5.25.zip

Abre el ZIP y busca el archivo win_bison.exe.

2. Instalación manual "quirúrgica"
   Copia ese archivo win_bison.exe y pégalo en la carpeta donde PowerShell te dijo que sí está el otro:

Ruta de destino: C:\ProgramData\chocolatey\bin\

Acción: Pégalo ahí y cámbiale el nombre a win_yacc.exe.

1. Mover y Renombrar (El paso clave)
   Toma esos dos archivos de tu carpeta de descargas y cópialos dentro de tu carpeta de proyecto: D:\NuevosAPartir20241019\dev_20241019\HTML_CS_JS\072_oauth_rfc_001\borrar003\bap

Una vez ahí, cámbiales el nombre así (puedes hacerlo con clic derecho en Windows):

win_bison.exe → cámbialo a yacc.exe

2. Compilación Final en Git Bash
   Ahora que los archivos tienen el nombre correcto y están en la misma carpeta que el código, ejecuta estos comandos en Git Bash:

Bash

# Limpiar intentos fallidos anteriores

rm -f parser.c parser.h lexer.c \*.o bap.exe

# Ejecutar el make usando los archivos locales (el ./ indica "esta carpeta")

make YACC="./yacc.exe" LEX="./flex.exe"

Exito: choco install winflexbison --force --params="'/yacc /flex'" -y
FALSE: Test-Path "C:\ProgramData\chocolatey\bin\win_yacc.exe"

Crea una carpeta llamada C:\tools\winflexbison.
Mueve todo el contenido del ZIP que descargaste (incluyendo la carpeta data y los .exe) a esa nueva carpeta. 2. Configura el PATH de Windows (Para siempre)
Esto hará que Windows reconozca los comandos en cualquier terminal (PowerShell, CMD o Git Bash):

En el buscador de Windows, escribe "Variables de entorno" y selecciona "Editar las variables de entorno del sistema".

Haz clic en el botón Variables de entorno.

En "Variables del sistema", busca la que se llama Path, selecciónala y haz clic en Editar.

Haz clic en Nuevo y pega la ruta: C:\tools\winflexbison.

Haz clic en Aceptar en todas las ventanas.

win_flex.exe → cámbialo a flex.exe

- Instalar directamente el .exe - pip install rfclint (ejecutado en gitbash) - Buscar bap.exe - en PS: python -c "import os, sys; print(os.path.join(sys.prefix, 'Scripts', 'bap.exe'))" - C:\Users\Byron\AppData\Local\Programs\Python\Python312\Scripts\bap.exe
  copiar archivo al proyecto
  copy "C:\Users\Byron\AppData\Local\Programs\Python\Python312\Scripts\bap.exe" "D:\NuevosAPartir20241019\dev_20241019\HTML_CS_JS\072_oauth_rfc_001\borrar003\bap\"

A

- **Observaciones**
  - **Generados automáticamente**
    - Status of This Memo
    - Copyright Notice

- **Generar .md a partir de .txt**
  - pandoc
    - Ir a <code>[pandoc-3.x.x-windows-x86_64.msi](https://github.com/jgm/pandoc/releases)</code>
    - bajar <code>pandoc-3.x.x-windows-x86_64.msi</code> y ejecutar
    - bajar <code>pandoc --version</code>
    - Ejecuatar: no funcionó <code>pandoc rfc6749.txt -f lwwn -t markdown -o rfc6749.md</code>
    - Ejecutar: <code>pandoc rfc6749.txt -f rst -t markdown -o rfc6749.md</code>
    -

- **ABNF Está definido formalmente en el RFC 5234.**
  - **Para que sirve:** Cuando se crea un protocolo (como HTTP, SMTP o las direcciones de correo electrónico), no se puede dejar la sintaxis a la interpretación. ABNF elimina la ambigüedad para que los programadores de todo el mundo escriban código que se entienda entre sí.
  - **Reglas básicas de ABNF**
    - A diferencia del BNF original, el **ABNF** es más sencillo de leer para humanos. Aquí tienes sus componentes clave:
      - Reglas de definición: Se usa = para definir una regla.
        - nombre = definicion

      - Alternativas: Se usa la barra / para indicar "esto o aquello".
        - respuesta = "SI" / "NO"

      - Repeticiones: Se usa un asterisco \*.
        - 4\*digit significa exactamente 4 dígitos.
        - \*digit significa cualquier cantidad de dígitos (incluyendo cero).

      - Terminales: Son los valores finales (caracteres o códigos ASCII).
        - CRLF = El salto de línea estándar de internet (Carriage Return + Line Feed).
        - DIGIT = Cualquier número del 0 al 9.

  - **¿Por qué es importante para ti?**
    - Si alguna vez estás programando un parser (analizador de texto) o configurando herramientas que manejan datos estructurados, verás estas reglas en la documentación técnica. Entender ABNF te permite leer cualquier estándar de la IETF sin adivinar cómo debe lucir el formato de los datos.

2. Puntos clave para la transformación
   Si vas a "limpiar" o adaptar el contenido, ten en cuenta estas reglas de formato para que el generador no falle:

Sangría (Indentation): En ABNF, si una regla ocupa varias líneas (como UNICODECHARNOCRLF), las líneas siguientes deben estar sangradas con espacios en blanco.

Comentarios: Usa el punto y coma (;) para añadir explicaciones dentro del bloque ABNF. Esto es muy útil para el archivo .txt final.

Operadores: \* / significa "alternativa" (OR).

- indica un rango de valores hexadecimales.

%x indica que el valor está en hexadecimal.

- **Encontrar el rfc6749.xml**
  - El RFC 6749 fue publicado en octubre de 2012. En esa época, el repositorio oficial de la IETF (rfc-editor.org/rfc/) no almacenaba de forma pública ni estandarizada los archivos XML fuente de la misma manera que lo hacen con los RFC más modernos en sus servidores de producción. Los documentos se indexaban principalmente en texto plano (.txt) y versiones maquetadas
    - [Archivo Orignial rfc6749 en xml](https://raw.githubusercontent.com/openid-foundation-japan/draft-ietf-oauth/master/rfc6749.xml)
      - <code>wget https://raw.githubusercontent.com/openid-foundation-japan/draft-ietf-oauth/master/rfc6749.xml</code>
- **Pasar el rfc6749.txt a rfc6749.xml**
  - **txt2rfc**
    - **Instalar**
      - <code>pip install txt2rfc</code>
    - **Ejecutar**
      - <code>txt2rfc rfc6749.txt -o rfc6749.xml</code>
  - **kramdown-rfc**
    - En lugar de generar el _xml_, escribirlo en _Markdown/Text_? Si quiere escribir sus borradores en Markdown o texto plano en lugar de XML, use una herramienta que convierte el Markdown en formato XML que el xml2rfc lee. The standard package for that is kramdown-rfc. You can install it alongside xml2rfc like this:
    - **Instalar**
      - <code>pip install kramdown-rfc</code>
    - **Ejecutar**
      - <code></code>
  - **id2xml**
    - [Para pasar de .txt a .xml] (https://github.com/ietf-tools/id2xml)
    - En lugar de generar el _xml_, escribirlo en _Markdown/Text_? Si quiere escribir sus borradores en Markdown o texto plano en lugar de XML, use una herramienta que convierte el Markdown en formato XML que el xml2rfc lee. The standard package for that is kramdown-rfc. You can install it alongside xml2rfc like this:
    - **Instalar**
      - <code>C:\Users\Byron\AppData\Local\Programs\Python\Python312\python.exe -m pip install id2xml</code>
    - **Ejecutar**
      - <code>id2xml rfc6749.txt -o rfc6749.xml</code>
- **Generar el .txt**
  - <code>xml2rfc ar.xml --text</code>
- **Prompt**
  - Traduce al español, conservando la escencia del rfcoriginal y el formato xml, para que yo pueda copiar y pegar en un notepad++ :
