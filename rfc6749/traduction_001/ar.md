---
title: The OAuth 2.0 Authorization Framework
abbrev: OAuth 2.0
category: std

# --- ESTAS SON LAS OPCIONES DE CONTROL PARA EL ÍNDICE ---
stand_alone: yes      # Genera un archivo XML completo e independiente
index_include: yes    # Incluye el índice de términos si lo hubiera
toc_include: yes      # Obliga a incluir la Tabla de Contenidos (Index)
# -----------------------------------------

docname: draft-ietf-oauth-v2-latest
submissiontype: IETF
number: 6749
obsoletes: 5849
date: 2012-10
consensus: true
v: 3
# Añade estas dos líneas específicamente:
ipr: trust200902
pi:
  toc: "yes"
  symrefs: "yes"
  sortrefs: "yes"
  compact: "yes"
  subcompact: "no"
  comments: "yes"
  inline: "yes"
toc: include
area: Security
workgroup: Web Authorization Protocol (oauth)
keyword:
 - security
 - authorization
 - oauth
 - framework
venue:
  group: oauth
  type: Working Group
  mail: oauth@ietf.org
  arch: https://datatracker.ietf.org/doc/draft-ietf-oauth-v2/

author:
 -
    fullname: Dick Hardt
    organization: Microsoft
    email: dick.hardt@gmail.com
    uri: http://dickhardt.org/
    role: editor

normative:
  # Aquí puedes comentar RFCs específicos si quieres recordar algo
  RFC2119:
  RFC2246:
  RFC2616:
  RFC2617:
  RFC2818:
  RFC3629:
  RFC3986:
  RFC4627:
  RFC4949:
  RFC5226:
  RFC5234:
  RFC5246:
  RFC6125:
  USASCII:
    title: "Coded Character Set -- 7-bit American Standard Code for Information Interchange"
    author:
      - organization: "American National Standards Institute"
        ins: "ANSI"
    seriesinfo:
      ANSI: "X3.4"
    date: 1986

  W3C.REC-html401-19991224:
    title: "HTML 4.01 Specification"
    author:
      - fullname: "D. Raggett"
      - fullname: "A. Le Hors"
      - fullname: "I. Jacobs"
    date: 1999-12-24
    seriesinfo:
      W3C Recommendation: "REC-html401-19991224"
    target: "http://www.w3.org/TR/1999/REC-html401-19991224"

  W3C.REC-xml-20081126:
    title: "Extensible Markup Language (XML) 1.0 (Fifth Edition)"
    author:
      - fullname: "T. Bray"
      - fullname: "J. Paoli"
      - fullname: "C. Sperberg-McQueen"
      - fullname: "E. Maler"
      - fullname: "F. Yergeau"
    date: 2008-11-26
    seriesinfo:
      W3C Recommendation: "REC-xml-20081126"
    target: "http://www.w3.org/TR/2008/REC-xml-20081126"

informative:
  # Referencias informativas adicionales
  RFC5849:
  RFC6750:
  OAuth-HTTP-MAC:
    title: "HTTP Authentication: MAC Access Authentication"
    author:
      - fullname: "E. Hammer-Lahav"
        role: "editor"
    date: 2012-02
    seriesinfo:
      Work in Progress: ""
  OAuth-SAML2:
    title: "SAML 2.0 Bearer Assertion Profiles for OAuth 2.0"
    author:
      - fullname: "B. Campbell"
      - fullname: "C. Mortimore"
    date: 2012-09
    seriesinfo:
      Work in Progress: ""
  OAuth-THREATMODEL:
    title: "OAuth 2.0 Threat Model and Security Considerations"
    author:
      - fullname: "T. Lodderstedt"
        role: "editor"
      - fullname: "M. McGloin"
      - fullname: "P. Hunt"
    date: 2012-10
    seriesinfo:
      Work in Progress: ""
  OAuth-WRAP:
    title: "OAuth Web Resource Authorization Profiles"
    author:
      - fullname: "D. Hardt"
        role: "editor"
      - fullname: "A. Tom"
      - fullname: "B. Eaton"
      - fullname: "Y. Goland"
    date: 2010-01
    seriesinfo:
      Work in Progress: ""

--- abstract

El marco de trabajo (framework) de autorización OAuth 2.0 permite que una aplicación de terceros (third-party application) obtenga acceso limitado a un servicio HTTP, ya sea en nombre de un propietario de recursos (Resource owner) a través de la orquestación de una interacción de aprobación entre dicho propietario de recursos (Resource owner) y el servicio HTTP, o permitiendo que la aplicación de terceros (third-party application) obtenga acceso en su propio nombre. Esta especificación reemplaza y deja obsoleto el protocolo OAuth 1.0 descrito en el RFC 5849.

--- middle

# Introducción
{:anchor="introduccion"}

En el modelo de comunicación cliente-servidor tradicional, el cliente solicita un recurso protegido en el servidor autenticándose con las credenciales del propietario del recurso. Para que el cliente pueda acceder a los recursos protegidos, el propietario del recurso comparte sus credenciales con el cliente. Esto plantea varios problemas y limitaciones:

* Las aplicaciones de terceros deben almacenar las credenciales del propietario del recurso para su uso futuro, normalmente una contraseña en texto plano.
* Los servidores deben soportar la autenticación de contraseñas, a pesar de las debilidades inherentes a las mismas.
* Las aplicaciones de terceros obtienen un acceso excesivamente amplio a los recursos protegidos del propietario, sin que este tenga capacidad para limitar el acceso a subconjuntos de recursos o por periodos de tiempo determinados.
* Los propietarios de los recursos no pueden revocar el acceso a un tercero de forma individual sin cambiar su propia contraseña, lo que revoca el acceso a todos los demás terceros.
* El compromiso de cualquier aplicación de terceros deja expuesta la contraseña del propietario del recurso y todos los datos protegidos por dicha contraseña.

OAuth aborda estos problemas introduciendo una capa de autorización y separando el rol del cliente del propietario del recurso. En OAuth, el cliente solicita acceso a los recursos controlados por el propietario del recurso pero hospedados por el servidor de recursos, y se le expide un conjunto de credenciales diferente al del propietario del recurso.

En lugar de utilizar las credenciales del propietario del recurso para acceder a los recursos protegidos, el cliente obtiene un token de acceso —una cadena que denota un alcance específico, una duración y otros atributos de acceso—. Los tokens de acceso son expedidos a clientes de terceros por un servidor de autorización con el consentimiento del propietario del recurso. El cliente utiliza el token de acceso para acceder a los recursos protegidos hospedados por el servidor de recursos.

Por ejemplo, un usuario final (propietario del recurso) puede conceder a un servicio de impresión (cliente) acceso a sus fotos protegidas almacenadas en un servicio de intercambio de fotos (servidor de recursos), sin compartir su nombre de usuario y contraseña con el servicio de impresión. En su lugar, se autentica directamente ante un servidor de confianza del servicio de intercambio de fotos (servidor de autorización), el cual emite al servicio de impresión credenciales específicas de delegación (token de acceso).

Esta especificación está diseñada para su uso con HTTP ([RFC2616]). El uso de OAuth sobre cualquier protocolo que no sea HTTP está fuera del alcance.

El protocolo OAuth 1.0 ([RFC5849]), publicado como un documento informativo, fue el resultado de un pequeño esfuerzo comunitario ad hoc. Esta especificación de la vía de estándares (Standards Track) se basa en la experiencia de despliegue de OAuth 1.0, así como en casos de uso adicionales y requisitos de extensibilidad recopilados de la comunidad de la IETF en general. El protocolo OAuth 2.0 no es compatible con versiones anteriores de OAuth 1.0. Ambas versiones pueden coexistir en la red, y las implementaciones pueden optar por soportar ambas. Sin embargo, es intención de esta especificación que las nuevas implementaciones soporten OAuth 2.0 tal como se especifica en este documento y que OAuth 1.0 se utilice únicamente para dar soporte a despliegues existentes. El protocolo OAuth 2.0 comparte muy pocos detalles de implementación con el protocolo OAuth 1.0. Los implementadores familiarizados con OAuth 1.0 deben abordar este documento sin ninguna suposición en cuanto a su estructura y detalles.

## Roles
{:anchor="roles"}

OAuth define cuatro roles:

propietario del recurso (resource owner):
: Una entidad capaz de conceder acceso a un recurso protegido. Cuando el propietario del recurso es una persona, se denomina usuario final.

servidor de recursos (resource server):
: El servidor que hospeda los recursos protegidos, capaz de aceptar y responder a solicitudes de recursos protegidos mediante el uso de tokens de acceso.

cliente (client):
: Una aplicación que realiza solicitudes de recursos protegidos en nombre del propietario del recurso y con su autorización. El término "cliente" no implica ninguna característica de implementación específica (por ejemplo, si la aplicación se ejecuta en un servidor, un escritorio u otro dispositivo).

servidor de autorización (authorization server):
: El servidor que emite tokens de acceso al cliente después de autenticar con éxito al propietario del recurso y obtener su autorización.

La interacción entre el servidor de autorización y el servidor de recursos está fuera del alcance de esta especificación. El servidor de autorización puede ser el mismo servidor que el servidor de recursos o una entidad separada. Un solo servidor de autorización puede emitir tokens de acceso aceptados por múltiples servidores de recursos.

## Protocolo de Flujo
{:anchor="protocolo-flujo"}

~~~~~~~~~~~
     +--------+                               +---------------+
     |        |--(A)- Authorization Request ->|   Resource    |
     |        |                               |    Owner      |
     |        |<-(B)-- Authorization Grant ---|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(C)-- Authorization Grant -->| Authorization |
     | Client |                               |     Server    |
     |        |<-(D)----- Access Token -------|               |
     |        |                               +---------------+
     |        |
     |        |                               +---------------+
     |        |--(E)----- Access Token ------>|    Resource   |
     |        |                               |     Server    |
     |        |<-(F)--- Protected Resource ---|               |
     +--------+                               +---------------+
~~~~~~~~~~~
{: #abstract-protrocol-flow title="Flujo de Protocolo Abstracto(Abstract Protocol Flow)"}

El flujo ilustrado en la figura anterior incluye los siguientes pasos:

(A) El cliente solicita la autorización del propietario del recurso. La solicitud de autorización puede hacerse directamente al propietario del recurso (como se muestra), o preferiblemente de forma indirecta a través del servidor de autorización como intermediario.

(B) El cliente recibe una concesión de autorización (authorization grant), que es una credencial que representa la autorización del propietario del recurso, expresada mediante uno de los cuatro tipos de concesión definidos en esta especificación (o mediante un tipo de extensión). El tipo de concesión de autorización depende del método utilizado por el cliente para solicitar la autorización y de los tipos soportados por el servidor de autorización.

(C) El cliente solicita un token de acceso autenticándose con el servidor de autorización y presentando la concesión de autorización.

(D) El servidor de autorización autentica al cliente y valida la concesión de autorización, y si es válida, emite un token de acceso.

(E) El cliente solicita el recurso protegido al servidor de recursos y se autentica presentando el token de acceso.

(F) El servidor de recursos valida el token de acceso y, si es válido, atiende la solicitud.

## Concesión de Autorización (Authorization Grant)
{:anchor="authorization-grant"}

Una concesión de autorización es una credencial que representa la autorización del propietario del recurso (para acceder a sus recursos protegidos) utilizada por el cliente para obtener un token de acceso. Esta especificación define cuatro tipos de concesión: código de autorización, implícita, credenciales de contraseña del propietario del recurso y credenciales del cliente, así como un mecanismo de extensibilidad para definir tipos adicionales.

### Código de Autorización (Authorization Code)
{:anchor="authorization-code"}

El código de autorización se obtiene utilizando un servidor de autorización como intermediario entre el cliente y el propietario del recurso. En lugar de solicitar la autorización directamente al propietario del recurso, el cliente redirige al propietario del recurso a un servidor de autorización (a través de su agente de usuario, como se define en [RFC2616]), el cual a su vez redirige al propietario del recurso de vuelta al cliente con el código de autorización.

Antes de redirigir al propietario del recurso de vuelta al cliente con el código de autorización, el servidor de autorización autentica al propietario del recurso y obtiene su autorización. Debido a que el propietario del recurso solo se autentica con el servidor de autorización, sus credenciales nunca se comparten con el cliente.

El código de autorización proporciona importantes beneficios de seguridad, como la capacidad de autenticar al cliente, así como la transmisión del token de acceso directamente al cliente sin pasarlo a través del agente de usuario del propietario del recurso y exponerlo potencialmente a otros, incluyendo al propietario del recurso.

### Implícita (Implicit)
{:anchor="implicit"}

La concesión implícita es un flujo de código de autorización simplificado optimizado para clientes implementados en un navegador utilizando un lenguaje de scripting como JavaScript. En el flujo implícito, en lugar de emitirse un código de autorización al cliente, se le emite directamente un token de acceso (como resultado de la autorización del propietario del recurso). El tipo de concesión es "implícita" porque no se emite ninguna credencial intermedia (como un código de autorización) para obtener posteriormente un token de acceso.

Al emitir un token de acceso durante el flujo implícito, el servidor de autorización no autentica al cliente. En algunos casos, la identidad del cliente puede ser verificada a través de la URI de redirección utilizada para entregar el token de acceso al cliente. El token de acceso puede quedar expuesto al propietario del recurso o a otras aplicaciones con acceso al agente de usuario del propietario del recurso.

Las concesiones implícitas mejoran la capacidad de respuesta y la eficiencia de algunos clientes (como las aplicaciones implementadas como un navegador interno), ya que reducen el número de viajes de ida y vuelta necesarios para obtener un token de acceso. Sin embargo, esta conveniencia debe sopesarse con las implicaciones de seguridad.

### Credenciales de Contraseña del Propietario del Recurso (Resource Owner Password Credentials)
{:anchor="resource-owner-password-credentials"}

Las credenciales de contraseña del propietario del recurso (es decir, nombre de usuario y contraseña) pueden utilizarse directamente como una concesión de autorización para obtener un token de acceso. Las credenciales deben utilizarse únicamente cuando exista un alto grado de confianza entre el propietario del recurso y el cliente (por ejemplo, si el cliente forma parte del sistema operativo del dispositivo o es una aplicación altamente privilegiada), y cuando no existan otros tipos de concesión de autorización disponibles (como un código de autorización).

Aunque este tipo de concesión requiere que el cliente acceda a las credenciales del propietario del recurso, estas se utilizan para una única solicitud y se intercambian por un token de acceso. Esto elimina la necesidad de que el cliente almacene las credenciales del propietario para su uso futuro, ya que se intercambian por un token de larga duración o un token de actualización.

### Credenciales del Cliente (Client Credentials)
{:anchor="client-credentials"}

Las credenciales del cliente (o cualquier otra forma de autenticación del cliente) pueden utilizarse como una concesión de autorización cuando el alcance de la autorización se limita a los recursos protegidos bajo el control del cliente, o a recursos protegidos previamente configurados con el servidor de autorización. Las credenciales del cliente se utilizan normalmente cuando el cliente actúa en su propio nombre (el cliente es también el propietario del recurso) o solicita acceso a recursos protegidos basándose en una autorización otorgada previamente al servidor de autorización.

## Tokens de Acceso (Access Tokens)
{:anchor="access-tokens"}

Los tokens de acceso son credenciales utilizadas para acceder a recursos protegidos. Un token de acceso es una cadena que representa una autorización emitida al cliente. La cadena suele ser opaca para el cliente. Los tokens representan atributos específicos de acceso (alcance, duración) otorgados por el propietario del recurso y aplicados por el servidor de recursos y el servidor de autorización.

El token puede denotar un identificador utilizado para recuperar la información de autorización o puede contener los datos de autorización de forma verificable (un string que contiene los datos y una firma). El uso de tokens de acceso requiere seguridad adicional (como el uso de TLS [RFC2818]) para evitar que sean interceptados.

El token de acceso proporciona una capa de abstracción que reemplaza un esquema de autenticación diferente (por ejemplo, nombre de usuario y contraseña) por un token único entendido por el servidor de recursos. Esta abstracción permite que los tokens de acceso sean más restrictivos que las credenciales utilizadas para obtenerlos, así como eliminar la necesidad de que el servidor de recursos entienda una amplia gama de métodos de autenticación.

Los tokens de acceso pueden tener diferentes formatos, estructuras y métodos de utilización (por ejemplo, propiedades criptográficas) basados en los requisitos de seguridad del servidor de recursos. Los atributos del token de acceso y los métodos utilizados para acceder a los recursos protegidos están fuera del alcance de esta especificación y son definidos por especificaciones complementarias como [RFC6750].

## Tokens de Actualización (Refresh Tokens)
{:anchor="refresh-tokens"}

Los tokens de actualización son credenciales utilizadas para obtener tokens de acceso. Los tokens de actualización son emitidos al cliente por el servidor de autorización y se utilizan para obtener un nuevo token de acceso cuando el actual caduca o deja de ser válido, o para obtener tokens de acceso adicionales con un alcance idéntico o más estrecho (los tokens de actualización pueden tener una vida útil más larga que los tokens de acceso). La emisión de un token de actualización es opcional a discreción del servidor de autorización. Si el servidor de autorización emite un token de actualización, este se incluye al emitir un token de acceso (paso (D) en la Sección 1.2).

Un token de actualización es una cadena que representa la autorización otorgada al cliente por el propietario del recurso. La cadena suele ser opaca para el cliente. El token denota un identificador utilizado para recuperar la información de autorización. A diferencia de los tokens de acceso, los tokens de actualización están destinados únicamente para ser utilizados con los servidores de autorización y nunca se envían a los servidores de recursos.

~~~~~~~~~~~
  +--------+                                           +---------------+
  |        |--(A)------- Authorization Grant --------->|               |
  |        |                                           |               |
  |        |<-(B)----------- Access Token -------------|               |
  |        |            & Refresh Token                |               |
  |        |                                           |               |
  |        |--(C)---- Access Token ------------------->|               |
  |        |                                           |    Resource   |
  |        |<-(D)--- Protected Resource ---------------|     Server    |
  | Client |                                           |               |
  |        |--(E)---- Access Token ------------------->|               |
  |        |                                           |               |
  |        |<-(F)--- Invalid Token Error --------------|               |
  |        |                                           +---------------+
  |        |                                           +---------------+
  |        |--(G)----------- Refresh Token ----------->|               |
  |        |                                           | Authorization |
  |        |<-(H)----------- Access Token -------------|     Server    |
  |        |           & Optional Refresh Token        |               |
  +--------+                                           +---------------+
~~~~~~~~~~~
{: #refreshing-expired-access-token title="Refresco de un Token de Acceso Caducado (Refreshing an Expired Access Token)"}

El flujo ilustrado en la Figura 2 incluye los siguientes pasos:

(A)  El cliente solicita un token de acceso autenticándose con el servidor de 
     autorización y presentando una concesión de autorización (authorization grant).

(B)  El servidor de autorización autentica al cliente y valida la concesión de 
     autorización, y si es válida, emite un token de acceso y un token de actualización.

(C)  El cliente realiza una solicitud de recurso protegido al servidor de recursos 
     presentando el token de acceso.

(D)  El servidor de recursos valida el token de acceso y, si es válido, atiende 
     la solicitud.

(E)  Los pasos (C) y (D) se repiten hasta que el token de acceso caduca. Si el 
     cliente sabe que el token de acceso ha caducado, salta al paso (G); de lo 
     contrario, realiza otra solicitud de recurso protegido.

(F)  Dado que el token de acceso es inválido, el servidor de recursos devuelve 
     un error de token inválido.

(G)  El cliente solicita un nuevo token de acceso autenticándose con el servidor 
     de autorización y presentando el token de actualización. Los requisitos de 
     autenticación del cliente se basan en el tipo de cliente y en las políticas 
     del servidor de autorización.

(H)  El servidor de autorización autentica al cliente y valida el token de 
     actualización, y si es válido, emite un nuevo token de acceso (y, 
     opcionalmente, un nuevo token de actualización).

Los pasos (C), (D), (E) y (F) están fuera del alcance de esta especificación, 
tal como se describe en la Sección 7.

## TLS (Transport Layer Security) (TLS Version)
{:anchor="transport-layer-security"}

Siempre que esta especificación utilice Seguridad en la Capa de Transporte (TLS), la versión (o versiones) apropiada de TLS variará con el tiempo, en función del despliegue generalizado y de las vulnerabilidades de seguridad conocidas. Al momento de escribir este documento, la versión 1.2 de TLS [RFC5246] es la versión más reciente, pero tiene una base de despliegue muy limitada y podría no estar fácilmente disponible para su implementación. La versión 1.0 de TLS [RFC2246] es la versión más ampliamente desplegada y proporcionará la interoperabilidad más amplia.

Las implementaciones también PODRÁN soportar mecanismos adicionales de seguridad en la capa de transporte que cumplan con sus requisitos de seguridad.

## Redirecciones HTTP (HTTP Redirections)
{:anchor="redirecciones-http"}

Esta especificación hace un uso extensivo de redireccionamientos HTTP, en los cuales el cliente o el servidor de autorización dirigen el agente de usuario del propietario del recurso hacia otro destino. Si bien los ejemplos en esta especificación muestran el uso del código de estado HTTP 302, cualquier otro método disponible a través del agente de usuario para lograr este redireccionamiento está permitido y se considera un detalle de implementación.

## Interoperatividad (Interoperability)
{:anchor="interoperability"}

OAuth 2.0 proporciona un marco de autorización enriquecido con propiedades de seguridad bien definidas. Sin embargo, al ser un marco enriquecido y altamente extensible con muchos componentes opcionales, por sí sola, es probable que esta especificación produzca una amplia gama de implementaciones no interoperables.

Además, esta especificación deja algunos componentes obligatorios parcial o totalmente sin definir (por ejemplo, el registro de clientes, las capacidades del servidor de autorización, el descubrimiento de puntos finales). Sin estos componentes, los clientes deben ser configurados manual y específicamente para un servidor de autorización y un servidor de recursos concretos con el fin de poder interoperar.

Este marco de trabajo fue diseñado con la clara expectativa de que el trabajo futuro definirá perfiles prescriptivos y las extensiones necesarias para lograr una interoperabilidad completa a escala web.

## Convenciones Notacionales
{:anchor="notational-conventions"}

{::boilerplate bcp14}

Las palabras clave "MUST" (DEBE), "MUST NOT" (NO DEBE), "REQUIRED" (OBLIGATORIO), "SHALL" (DEBERÁ), "SHALL NOT" (NO DEBERÁ), "SHOULD" (DEBERÍA), "SHOULD NOT" (NO DEBERÍA), "RECOMMENDED" (RECOMENDADO), "MAY" (PODRÁ) y "OPTIONAL" (OPCIONAL) en este documento deben interpretarse como se describe en [RFC2119].

A menos que se especifique lo contrario, todos los parámetros de protocolo NO DEBEN aparecer más de una vez por solicitud o respuesta.

PRIMERO BYRON

# Registro del Cliente (Client Registration)

Antes de iniciar el protocolo, el cliente se registra ante el servidor de autorización. Los medios a través de los cuales el cliente se registra están fuera del alcance de esta especificación, pero normalmente implican la interacción del usuario final con un formulario de registro HTML.

El registro del cliente no requiere una interacción directa entre el cliente y el servidor de autorización. Cuando el servidor de autorización lo admite, el registro puede basarse en otros medios para establecer la confianza y obtener las propiedades requeridas del cliente (por ejemplo, URI de redireccionamiento, tipo de cliente). Por ejemplo, el registro puede lograrse utilizando una aserción autoemitida o emitida por un tercero, o mediante el servidor de autorización realizando el descubrimiento del cliente utilizando un canal seguro.

Al registrar un cliente, el desarrollador del cliente DEBERÁ (SHALL):

* especificar el tipo de cliente como se describe en la Sección 2.1,
* proporcionar sus URIs de redireccionamiento del cliente como se describe en la Sección 3.1.2, y
* incluir cualquier otra información requerida por el servidor de autorización (por ejemplo, nombre de la aplicación, sitio web, descripción, imagen del logotipo, la aceptación de términos legales).

## Tipos de Cliente (Client Types)

OAuth define dos tipos de clientes, basándose en su capacidad para autenticarse de forma segura con el servidor de autorización (es decir, la capacidad de mantener la confidencialidad de sus credenciales de cliente):

confidencial (confidential)
:   Clientes capaces de mantener la confidencialidad de sus credenciales (por ejemplo, un cliente implementado en un servidor seguro con acceso restringido a las credenciales del cliente), o capaces de realizar una autenticación segura del cliente utilizando otros medios.

público (public)
:   Clientes incapaces de mantener la confidencialidad de sus credenciales (por ejemplo, clientes que se ejecutan en el dispositivo utilizado por el propietario del recurso, como una aplicación nativa instalada o una aplicación basada en un navegador web), e incapaces de una autenticación segura del cliente a través de cualquier otro medio.

La designación del tipo de cliente se basa en la definición del servidor de autorización sobre la autenticación segura y sus niveles aceptables de exposición de las credenciales del cliente. El servidor de autorización NO DEBERÍA (SHOULD NOT) hacer suposiciones sobre el tipo de cliente.

Un cliente puede implementarse como un conjunto distribuido de componentes, cada uno con un tipo de cliente y contexto de seguridad diferente. Si el servidor de autorización no proporciona soporte para dichos clientes, el cliente DEBERÍA (SHOULD) registrar cada componente como un cliente separado.

Esta especificación se ha diseñado en torno a los siguientes perfiles de cliente:

aplicación web (web application)
:   Una aplicación web es un cliente confidencial que se ejecuta en un servidor web. Las credenciales del cliente y los tokens de acceso no se exponen al propietario del recurso.

aplicación basada en agente de usuario (user-agent-based application)
:   Es un cliente público donde el código se descarga y ejecuta en un agente de usuario (ej. navegador). Los datos del protocolo son accesibles para el propietario del recurso.

aplicación nativa (native application)
:   Una aplicación nativa es un cliente público instalado y ejecutado en el dispositivo utilizado por el propietario del recurso. Los datos del protocolo y las credenciales son accesibles para el propietario del recurso. Se asume que cualquier credencial de autenticación del cliente incluida en la aplicación puede ser extraída. Por otro lado, las credenciales emitidas dinámicamente, como los tokens de acceso o los tokens de actualización (refresh tokens), pueden recibir un nivel aceptable de protección. Como mínimo, estas credenciales están protegidas contra servidores hostiles con los que la aplicación pueda interactuar. En algunas plataformas, estas credenciales podrían estar protegidas frente a otras aplicaciones que residan en el mismo dispositivo.

## Identificador del Cliente (Client Identifier)

El servidor de autorización emite al cliente registrado un identificador de cliente: una cadena única que representa la información de registro proporcionada por el cliente. El identificador del cliente no es un secreto; se expone al propietario del recurso y NO DEBE (MUST NOT) usarse solo para la autenticación del cliente. El identificador del cliente es único para el servidor de autorización.

El tamaño de la cadena del identificador del cliente queda sin definir en esta especificación. El cliente debería evitar hacer suposiciones sobre el tamaño del identificador. El servidor de autorización DEBERÍA (SHOULD) documentar el tamaño de cualquier identificador que emita.

## Autenticación del Cliente (Client Authentication)

Si el tipo de cliente es confidencial, el cliente y el servidor de autorización establecen un método de autenticación de cliente adecuado para los requisitos de seguridad del servidor de autorización. El servidor de autorización PUEDE (MAY) aceptar cualquier forma de autenticación de cliente que cumpla con sus requisitos de seguridad.

A los clientes confidenciales normalmente se les emite (o establecen) un conjunto de credenciales de cliente utilizadas para autenticarse ante el servidor de autorización (por ejemplo, contraseña, par de claves pública/privada).

El servidor de autorización PUEDE (MAY) establecer un método de autenticación de cliente con clientes públicos. Sin embargo, el servidor de autorización NO DEBE (MUST NOT) confiar en la autenticación de un cliente público con el propósito de identificar al cliente.

El cliente NO DEBE (MUST NOT) utilizar más de un método de autenticación en cada solicitud.

### Contraseña del Cliente (Client Password)

Los clientes que posean una contraseña de cliente PUEDEN (MAY) utilizar el esquema de autenticación HTTP Basic, tal como se define en [RFC2617], para autenticarse ante el servidor de autorización. El identificador del cliente se codifica utilizando el algoritmo de codificación "application/x-www-form-urlencoded" según el Apéndice B, y el valor codificado se utiliza como nombre de usuario; la contraseña del cliente se codifica utilizando el mismo algoritmo y se utiliza como contraseña. El servidor de autorización DEBE (MUST) admitir el esquema de autenticación HTTP Basic para autenticar a los clientes a los que se les haya emitido una contraseña de cliente.

Por ejemplo (con saltos de línea adicionales solo para fines de visualización):

`Authorization: Basic czZCaGRSa3F0Mzo3RmpmcDBaQnIxS3REUmJuZlZkbUl3`

Alternativamente, el servidor de autorización PUEDE (MAY) permitir incluir las credenciales del cliente en el cuerpo de la solicitud (request-body) usando los siguientes parámetros: 

client_id
:   REQUERIDO. El identificador del cliente emitido al cliente durante el proceso de registro descrito en la Sección 2.2.

client_secret
:   REQUERIDO. El secreto del cliente (client secret). El cliente PUEDE (MAY) omitir el parámetro si el secreto del cliente es una cadena vacía.

La inclusión de las credenciales del cliente en el cuerpo de la solicitud (request-body) utilizando los dos parámetros NO SE RECOMIENDA (NOT RECOMMENDED) y DEBERÍA (SHOULD) limitarse a los clientes que no puedan utilizar directamente el esquema de autenticación HTTP Basic (u otros esquemas de autenticación HTTP basados en contraseña). Los parámetros solo pueden transmitirse en el cuerpo de la solicitud y NO DEBEN (MUST NOT) incluirse en el URI de la solicitud.

Por ejemplo, una solicitud para actualizar un token de acceso (Sección 6) utilizando los parámetros del cuerpo (con saltos de línea adicionales solo para fines de visualización):

~~~
POST /token HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA
&client_id=s6BhdRkqt3&client_secret=7Fjfp0ZBr1KtDRbnfVdmIw
~~~

El servidor de autorización DEBE (MUST) requerir el uso de TLS, tal como se describe en la Sección 1.6, al enviar solicitudes utilizando la autenticación por contraseña.

Dado que este método de autenticación del cliente implica una contraseña, el servidor de autorización DEBE (MUST) proteger cualquier punto de conexión (endpoint) que lo utilice contra ataques de fuerza bruta.

### Otros Métodos de Autenticación (Other Authentication Methods)

El servidor de autorización PUEDE (MAY) admitir cualquier esquema de autenticación HTTP adecuado que coincida con sus requisitos de seguridad. Al utilizar otros métodos de autenticación, el servidor de autorización DEBE (MUST) definir un mapeo entre el identificador del cliente (registro de registro) y el esquema de autenticación.

## Clientes No Registrados (Unregistered Clients)

Esta especificación no excluye el uso de clientes no registrados. Sin embargo, el uso de dichos clientes está fuera del alcance de esta especificación y requiere un análisis de seguridad adicional y una revisión de su impacto en la interoperabilidad.

# Puntos de Conexión del Protocolo (Protocol Endpoints)

El proceso de autorización utiliza dos puntos de conexión del servidor de autorización:

* Punto de conexión de autorización (Authorization endpoint): utilizado por el cliente para obtener la autorización del propietario del recurso vía user-agent redirection.

* Punto de conexión de token (Token endpoint): utilizado por el cliente para intercambiar una concesión de autorización (authorization grant) por un token de acceso, típicamente con autenticación del cliente (client authentication).

Así como un punto de conexión del cliente:

* Punto de conexión de redireccionamiento (Redirection endpoint): utilizado por el servidor de autorización para devolver respuestas que contienen credenciales de autorización al cliente a través del agente de usuario (user-agent) del propietario del recurso.

No todos los tipos de concesión de autorización utilizan ambos puntos de conexión. Los tipos de concesión de extensión PUEDEN (MAY) definir puntos de conexión adicionales según sea necesario.

## Punto de Conexión de Autorización (Authorization Endpoint)

El punto de conexión de autorización se utiliza para interactuar con el propietario del recurso y obtener una concesión de autorización. El servidor de autorización DEBE (MUST) primero verificar la identidad del propietario del recurso. La forma en que el servidor de autorización autentica al propietario del recurso (por ejemplo, inicio de sesión con nombre de usuario y contraseña, cookies de sesión) está fuera del alcance de esta especificación.

Los medios a través de los cuales el cliente obtiene la ubicación del punto de conexión de autorización están fuera del alcance de esta especificación, pero la ubicación normalmente se proporciona en la documentación del servicio.

El URI del punto de conexión PUEDE (MAY) incluir un componente de consulta (query) con formato "application/x-www-form-urlencoded" (según el Apéndice B) ([RFC3986] Sección 3.4), el cual DEBE (MUST) conservarse al añadir parámetros de consulta adicionales. El URI del punto de conexión NO DEBE (MUST NOT) incluir un componente de fragmento.

Dado que las solicitudes al punto de conexión de autorización resultan en la autenticación del usuario y en la transmisión de credenciales en texto claro (en la respuesta HTTP), el servidor de autorización DEBE (MUST) requerir el uso de TLS, tal como se describe en la Sección 1.6, al enviar solicitudes al punto de conexión de autorización.

El servidor de autorización DEBE (MUST) admitir el uso del método HTTP "GET" [RFC2616] para el punto de conexión de autorización y también PUEDE (MAY) admitir el uso del método "POST".

Los parámetros enviados sin un valor DEBEN (MUST) tratarse como si hubieran sido omitidos de la solicitud. El servidor de autorización DEBE (MUST) ignorar los parámetros de solicitud no reconocidos. Los parámetros de solicitud y respuesta NO DEBEN (MUST NOT) incluirse más de una vez.

### Tipo de Respuesta (Response Type)

El punto de conexión de autorización es utilizado por los flujos de tipo de concesión de código de autorización (authorization code grant) y de tipo de concesión implícita (implicit grant). El cliente informa al servidor de autorización sobre el tipo de concesión deseado utilizando el siguiente parámetro:

`response_type`
:   REQUERIDO. El valor DEBE (MUST) ser "code" para solicitar un código de autorización como se describe en la Sección 4.1.1, "token" para solicitar un token de acceso (concesión implícita) como se describe en la Sección 4.2.1, o un valor de extensión registrado como se describe en la Sección 8.4.

Los tipos de respuesta de extensión PUEDEN (MAY) contener una lista de valores delimitados por espacios (%x20), donde el orden de los valores no importa (por ejemplo, el tipo de respuesta "a b" es el mismo que "b a"). El significado de dichos tipos de respuesta compuestos se define en sus respectivas especificaciones.

Si a una solicitud de autorización le falta el parámetro "response_type", o si el tipo de respuesta no se entiende, el servidor de autorización DEBE (MUST) devolver una respuesta de error tal como se describe en la Sección 4.1.2.1.

### Punto de Conexión de Redireccionamiento (Redirection Endpoint)

Tras finalizar su interacción con el propietario del recurso, el servidor de autorización dirige el agente de usuario (user-agent) del propietario del recurso de vuelta al cliente. El servidor de autorización redirige el agente de usuario al punto de conexión de redireccionamiento del cliente establecido previamente con el servidor de autorización durante el proceso de registro del cliente o al realizar la solicitud de autorización.

El URI del punto de conexión de redireccionamiento DEBE (MUST) ser un URI absoluto, tal como se define en la Sección 4.3 de [RFC3986]. El URI del punto de conexión PUEDE (MAY) incluir un componente de consulta (query) con formato "application/x-www-form-urlencoded" (según el Apéndice B) ([RFC3986] Sección 3.4), el cual DEBE (MUST) conservarse al añadir parámetros de consulta adicionales. El URI del punto de conexión NO DEBE (MUST NOT) incluir un componente de fragmento.

#### Confidencialidad de la Solicitud al Punto de Conexión

El punto de conexión de redireccionamiento DEBERÍA (SHOULD) requerir el uso de TLS, tal como se describe en la Sección 1.6, cuando el tipo de respuesta solicitado es "code" (código) o "token", o cuando la solicitud de redireccionamiento resulte en la transmisión de credenciales sensibles a través de una red abierta. Esta especificación no impone el uso obligatorio de TLS porque, en el momento de escribir este documento, exigir a los clientes que implementen TLS es un obstáculo significativo para muchos desarrolladores. Si TLS no está disponible, el servidor de autorización DEBERÍA (SHOULD) advertir al propietario del recurso sobre la inseguridad del punto de conexión antes de la redirección (por ejemplo, mostrando un mensaje durante la solicitud de autorización).

La falta de seguridad en la capa de transporte puede tener un impacto grave en la seguridad del cliente y de los recursos protegidos a los que está autorizado a acceder. El uso de seguridad en la capa de transporte es particularmente crítico cuando el proceso de autorización se utiliza como una forma de autenticación delegada del usuario final por parte del cliente (por ejemplo, servicios de inicio de sesión de terceros).

#### Requisitos de Registro

El servidor de autorización DEBE (MUST) requerir que los siguientes clientes registren su punto de conexión de redireccionamiento:

* Clientes públicos.
* Clientes confidenciales que utilicen el tipo de concesión implícita (implicit grant).

El servidor de autorización DEBERÍA (SHOULD) requerir que todos los clientes registren su punto de conexión de redireccionamiento antes de utilizar el punto de conexión de autorización.

El servidor de autorización DEBERÍA (SHOULD) requerir que el cliente proporcione el URI de redireccionamiento completo (el cliente PUEDE [MAY] utilizar el parámetro de solicitud "state" para lograr la personalización por cada solicitud). Si no es posible requerir el registro del URI de redireccionamiento completo, el servidor de autorización DEBERÍA (SHOULD) requerir el registro del esquema (scheme), autoridad (authority) y ruta (path) del URI (permitiendo al cliente variar dinámicamente solo el componente de consulta [query] del URI de redireccionamiento al solicitar la autorización).

El servidor de autorización PUEDE (MAY) permitir que el cliente registre múltiples puntos de conexión de redireccionamiento.

La falta de un requisito de registro del URI de redireccionamiento puede permitir a un atacante utilizar el punto de conexión de autorización como un redireccionador abierto (open redirector), tal como se describe en la Sección 10.15.

#### Configuración Dinámica

Si se han registrado múltiples URIs de redireccionamiento, si solo se ha registrado una parte del URI de redireccionamiento, o si no se ha registrado ningún URI de redireccionamiento, el cliente DEBE (MUST) incluir un URI de redireccionamiento en la solicitud de autorización utilizando el parámetro de solicitud "redirect_uri".

Cuando se incluye un URI de redireccionamiento en una solicitud de autorización, el servidor de autorización DEBE (MUST) comparar y hacer coincidir el valor recibido con al menos uno de los URIs de redireccionamiento registrados (o componentes de URI), según se define en la Sección 6 de [RFC3986], en caso de que se hayan registrado URIs de redireccionamiento. Si el registro del cliente incluyó el URI de redireccionamiento completo, el servidor de autorización DEBE (MUST) comparar los dos URIs mediante una comparación de cadenas simple (simple string comparison), tal como se define en la Sección 6.2.1 de [RFC3986].

#### 3.1.2.4. Punto de Conexión Inválido (Invalid Endpoint)

Si una solicitud de autorización falla la validación debido a un URI de redireccionamiento ausente, inválido o que no coincide, el servidor de autorización DEBERÍA (SHOULD) informar al propietario del recurso sobre el error y NO DEBE (MUST NOT) redirigir automáticamente al agente de usuario al URI de redireccionamiento inválido.

#### 3.1.2.5. Contenido del Punto de Conexión (Endpoint Content)

La solicitud de redireccionamiento al punto de conexión del cliente normalmente da como resultado una respuesta en forma de documento HTML, procesada por el agente de usuario. Si la respuesta HTML se sirve directamente como resultado de la solicitud de redireccionamiento, cualquier script incluido en el documento HTML se ejecutará con acceso total al URI de redireccionamiento y a las credenciales que contiene.

El cliente NO DEBERÍA (SHOULD NOT) incluir ningún script de terceros (por ejemplo, análisis de terceros, complementos sociales, redes publicitarias) en la respuesta del punto de conexión de redireccionamiento. En su lugar, DEBERÍA (SHOULD) extraer las credenciales del URI y redirigir nuevamente al agente de usuario a otro punto de conexión sin exponer las credenciales (en el URI o en cualquier otro lugar). Si se incluyen scripts de terceros, el cliente DEBE (MUST) asegurarse de que sus propios scripts (utilizados para extraer y eliminar las credenciales del URI) se ejecuten primero.

## Punto de Conexión de Token (Token Endpoint)

El punto de conexión de token es utilizado por el cliente para obtener un token de acceso mediante la presentación de su concesión de autorización (authorization grant) o token de actualización (refresh token). El punto de conexión de token se utiliza con todos los tipos de concesión de autorización, excepto con el tipo de concesión implícita (implicit grant), dado que en este último el token de acceso se emite directamente.

Los medios a través de los cuales el cliente obtiene la ubicación del punto de conexión de token están fuera del alcance de esta especificación, pero la ubicación normalmente se proporciona en la documentación del servicio.

El URI del punto de conexión PUEDE (MAY) incluir un componente de consulta (query) con formato "application/x-www-form-urlencoded" (según el Apéndice B) ([RFC3986] Sección 3.4), el cual DEBE (MUST) conservarse al añadir parámetros de consulta adicionales. El URI del punto de conexión NO DEBE (MUST NOT) incluir un componente de fragmento.

Dado que las solicitudes al punto de conexión de token resultan en la transmisión de credenciales en texto claro (tanto en la solicitud como en la respuesta HTTP), el servidor de autorización DEBE (MUST) requerir el uso de TLS, tal como se describe en la Sección 1.6, al enviar solicitudes al punto de conexión de token.

El cliente DEBE (MUST) utilizar el método HTTP "POST" al realizar solicitudes de tokens de acceso.

Los parámetros enviados sin un valor DEBEN (MUST) tratarse como si hubieran sido omitidos de la solicitud. El servidor de autorización DEBE (MUST) ignorar los parámetros de solicitud no reconocidos. Los parámetros de solicitud y respuesta NO DEBEN (MUST NOT) incluirse más de una vez.

### Autenticación del Cliente (Client Authentication)

Los clientes confidenciales u otros clientes a los que se les hayan emitido credenciales de cliente DEBEN (MUST) autenticarse ante el servidor de autorización, tal como se describe en la Sección 2.3, al realizar solicitudes al punto de conexión de token. La autenticación del cliente se utiliza para:

* **Forzar la vinculación** de los tokens de actualización (refresh tokens) y los códigos de autorización con el cliente al que fueron emitidos. La autenticación del cliente es crítica cuando un código de autorización se transmite al punto de conexión de redireccionamiento a través de un canal inseguro o cuando el URI de redireccionamiento no ha sido registrado en su totalidad.

* **Recuperarse tras el compromiso de un cliente** mediante la desactivación del cliente o el cambio de sus credenciales, evitando así que un atacante abuse de tokens de actualización robados. Cambiar un único conjunto de credenciales de cliente es significativamente más rápido que revocar un conjunto completo de tokens de actualización.

* **Implementar mejores prácticas de gestión de autenticación**, que requieren la rotación periódica de credenciales. La rotación de un conjunto completo de tokens de actualización puede ser difícil, mientras que la rotación de un único conjunto de credenciales de cliente es significativamente más sencilla.

Un cliente PUEDE (MAY) utilizar el parámetro de solicitud "client_id" para identificarse al enviar solicitudes al punto de conexión de token. En la solicitud de "grant_type" de tipo "authorization_code" al punto de conexión de token, un cliente no autenticado DEBE (MUST) enviar su "client_id" para evitar aceptar inadvertidamente un código destinado a un cliente con un "client_id" diferente. Esto protege al cliente contra la sustitución del código de autorización (no proporciona seguridad adicional para el recurso protegido).

## Alcance del Token de Acceso (Access Token Scope)

Los puntos de conexión de autorización y de token permiten al cliente especificar el alcance de la solicitud de acceso mediante el parámetro de solicitud "scope". A su vez, el servidor de autorización utiliza el parámetro de respuesta "scope" para informar al cliente sobre el alcance del token de acceso emitido.

El valor del parámetro "scope" se expresa como una lista de cadenas sensibles a mayúsculas y minúsculas, delimitadas por espacios. Las cadenas son definidas por el servidor de autorización. Si el valor contiene múltiples cadenas delimitadas por espacios, su orden no importa y cada cadena añade un rango de acceso adicional al alcance solicitado.



     scope       = scope-token *( SP scope-token )
     scope-token = 1*( %x21 / %x23-5B / %x5D-7E )

El servidor de autorización PUEDE (MAY) ignorar total o parcialmente el alcance solicitado por el cliente, basándose en la política del servidor de autorización o en las instrucciones del propietario del recurso. Si el alcance del token de acceso emitido es diferente al solicitado por el cliente, el servidor de autorización DEBE (MUST) incluir el parámetro de respuesta "scope" para informar al cliente sobre el alcance real otorgado.

Si el cliente omite el parámetro "scope" al solicitar la autorización, el servidor de autorización DEBE (MUST) procesar la solicitud utilizando un valor por defecto predefinido o rechazar la solicitud indicando un alcance inválido. El servidor de autorización DEBERÍA (SHOULD) documentar sus requisitos de alcance y su valor por defecto (si está definido).

SEGUNDA BYRON

# Convenciones y Definiciones

{::boilerplate bcp14-tagged}

Nota: Las palabras clave mencionadas arriba se traducen en este documento como DEBE, NO DEBE, DEBERÍA, etc.

# Consideraciones de Seguridad

This section is dedicated to the security considerations of OAuth 2.0...

# OeifinL...BYRON...Consideraciones de la IANA

This document includes various IANA registrations...

**NUMERAL SEIS BYRON**

# Renovación de un Token de Acceso (Refreshing an Access Token)

Si el servidor de autorización emitió un token de actualización (*refresh token*) al cliente, este realiza una solicitud de renovación al punto de acceso de token añadiendo los siguientes parámetros, utilizando el formato "application/x-www-form-urlencoded" según el Apéndice B con una codificación de caracteres UTF-8 en el cuerpo de la entidad de la solicitud HTTP:

**grant_type**
: OBLIGATORIO. El valor DEBE establecerse como "refresh_token".

**refresh_token**
: OBLIGATORIO. El token de actualización emitido al cliente.

**scope**
: OPCIONAL. El alcance de la solicitud de acceso según lo descrito en la Sección 3.3. El alcance solicitado NO DEBE incluir ningún alcance que no haya sido otorgado originalmente por el propietario del recurso; si se omite, se tratará como equivalente al alcance otorgado originalmente por dicho propietario.

Debido a que los tokens de actualización (*refresh tokens*) son típicamente credenciales de larga duración utilizadas para solicitar tokens de acceso adicionales, el token de actualización está vinculado al cliente al que fue emitido. Si el tipo de cliente es confidencial o si al cliente se le emitieron credenciales de cliente (o se le asignaron otros requisitos de autenticación), el cliente DEBE autenticarse ante el servidor de autorización como se describe en la Sección 3.2.1.

Por ejemplo, el cliente realiza la siguiente solicitud HTTP utilizando seguridad de capa de transporte (con saltos de línea adicionales solo para fines de visualización):

```http
POST /token HTTP/1.1
Host: server.example.com
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token&refresh_token=tGzv3JOkF0XG5Qx2TlKWIA

El servidor de autorización DEBE (MUST):

* Requerir la autenticación del cliente para clientes confidenciales o para cualquier cliente al que se le hayan emitido credenciales de cliente (o que tenga otros requisitos de autenticación).

* Autenticar al cliente si se incluye la autenticación del cliente y garantizar que el token de actualización fue emitido para el cliente autenticado.

* Validar el token de actualización.

Si la solicitud es válida y está autorizada, el servidor de autorización emite un token de acceso como se describe en la Sección 5.1. Si la solicitud falla en la verificación o es inválida, el servidor de autorización devuelve una respuesta de error como se describe en la Sección 5.2.

El servidor de autorización PUEDE emitir un nuevo token de actualización, en cuyo caso el cliente DEBE descartar el antiguo token de actualización y reemplazarlo por el nuevo. El servidor de autorización PUEDE revocar el antiguo token de actualización después de emitir uno nuevo al cliente. Si se emite un nuevo token de actualización, el alcance (*scope*) del mismo DEBE ser idéntico al del token de actualización incluido por el cliente en la solicitud.

# Acceso a Recursos Protegidos (Accessing Protected Resources)

El cliente accede a los recursos protegidos presentando el token de acceso al servidor de recursos. El servidor de recursos DEBE validar el token de acceso y garantizar que no haya expirado y que su alcance (*scope*) cubra el recurso solicitado. Los métodos utilizados por el servidor de recursos para validar el token de acceso (así como cualquier respuesta de error) están fuera del alcance de esta especificación, pero generalmente implican una interacción o coordinación entre el servidor de recursos y el servidor de autorización.

El método mediante el cual el cliente utiliza el token de acceso para autenticarse ante el servidor de recursos depende del tipo de token de acceso emitido por el servidor de autorización. Típicamente, esto implica el uso del campo de encabezado de solicitud HTTP "Authorization" {{RFC2617}} con un esquema de autenticación definido por la especificación del tipo de token de acceso utilizado, como por ejemplo {{RFC6750}}.

### Tipos de Token de Acceso (Access Token Types)

El tipo de token de acceso proporciona al cliente la información requerida para utilizar con éxito el token de acceso al realizar una solicitud de recurso protegido (junto con los atributos específicos del tipo). El cliente NO DEBE utilizar un token de acceso si no comprende el tipo de token.

Por ejemplo, el tipo de token "bearer" definido en {{RFC6750}} se utiliza simplemente incluyendo la cadena del token de acceso en la solicitud:

```http
GET /resource/1 HTTP/1.1
Host: example.com
Authorization: Bearer mF_9.B5f-4.1JqM

mientras que el tipo de token "mac" definido en [OAuth-HTTP-MAC] se utiliza emitiendo una clave de Código de Autenticación de Mensajes (MAC) junto con el token de acceso, la cual se emplea para firmar ciertos componentes de las solicitudes HTTP:

```http
GET /resource/1 HTTP/1.1
Host: example.com
Authorization: MAC id="h480djs93hd8",
                nonce="274312:dj83hs9s",
                mac="kDZvddkndxvhGRXZhvuDjEWhGeE="

Los ejemplos anteriores se proporcionan únicamente con fines ilustrativos. Se recomienda a los desarrolladores consultar las especificaciones {{RFC6750}} y [OAuth-HTTP-MAC] antes de su uso.

Cada definición de tipo de token de acceso especifica los atributos adicionales (si los hay) enviados al cliente junto con el parámetro de respuesta "access_token". También define el método de autenticación HTTP utilizado para incluir el token de acceso al realizar una solicitud de recurso protegido.

## Respuesta de Error (Error Response)

Si una solicitud de acceso a un recurso falla, el servidor de recursos DEBERÍA informar al cliente sobre el error. Aunque los detalles específicos de dichas respuestas de error están fuera del alcance de esta especificación, este documento establece en la Sección 11.4 un registro común de valores de error para ser compartidos entre los esquemas de autenticación de tokens de OAuth.

Los nuevos esquemas de autenticación diseñados principalmente para la autenticación de tokens de OAuth DEBERÍAN definir un mecanismo para proporcionar un código de estado de error al cliente, en el cual los valores de error permitidos estén inscritos en el registro de errores establecido por esta especificación.

Dichos esquemas PUEDEN limitar el conjunto de códigos de error válidos a un subconjunto de los valores registrados. Si el código de error se devuelve mediante un parámetro con nombre, el nombre del parámetro DEBERÍA ser "error".

Otros esquemas capaces de ser utilizados para la autenticación de tokens de OAuth, pero que no han sido diseñados principalmente para ese propósito, PUEDEN vincular sus valores de error al registro de la misma manera.

Los nuevos esquemas de autenticación PUEDEN optar por especificar también el uso de los parámetros "error_description" y "error_uri" para devolver información de error de manera paralela a su uso en esta especificación.

# Extensibilidad (Extensibility)

## Definición de Tipos de Token de Acceso (Defining Access Token Types)

Los tipos de token de acceso pueden definirse de una de dos maneras: registrándose en el registro de Tipos de Token de Acceso (siguiendo los procedimientos de la Sección 11.1), o utilizando un URI absoluto único como nombre.

Los tipos que utilicen un nombre de URI DEBERÍAN limitarse a implementaciones específicas de proveedores que no sean de aplicación común y que sean específicas de los detalles de implementación del servidor de recursos donde se utilizan.

Todos los demás tipos DEBEN registrarse. Los nombres de los tipos DEBEN ajustarse al ABNF `type-name`. Si la definición del tipo incluye un nuevo esquema de autenticación HTTP, el nombre del tipo DEBERÍA ser idéntico al nombre del esquema de autenticación HTTP (según lo definido por [RFC2617]). El tipo de token "example" está reservado para su uso en ejemplos.

```abnf
type-name  = 1*name-char
name-char  = "-" / "." / "_" / DIGIT / ALPHA

## Definición de Nuevos Parámetros de Punto de Acceso

Los nuevos parámetros de solicitud o respuesta para su uso con el punto de acceso de autorización o el punto de acceso de token se definen y registran en el registro de Parámetros OAuth siguiendo el procedimiento de la Sección 11.2.

Los nombres de los parámetros DEBEN ajustarse al ABNF `param-name`, y la sintaxis de los valores de los parámetros DEBE estar bien definida (por ejemplo, utilizando ABNF o una referencia a la sintaxis de un parámetro existente).

```abnf
param-name  = 1*name-char
name-char   = "-" / "." / "_" / DIGIT / ALPHA

## Definición de Nuevos Tipos de Concesión de Autorización

Se pueden definir nuevos tipos de concesión de autorización (*grant types*) asignándoles un URI absoluto único para su uso con el parámetro "grant_type". Si el tipo de concesión de extensión requiere parámetros adicionales en el punto de acceso de token, estos DEBEN registrarse en el registro de Parámetros OAuth como se describe en la Sección 11.2.

## Definición de Nuevos Tipos de Respuesta del Punto de Acceso de Autorización

Los nuevos tipos de respuesta para su uso con el punto de acceso de autorización se definen y registran en el registro de Tipos de Respuesta del Punto de Acceso de Autorización siguiendo el procedimiento de la Sección 11.3. Los nombres de los tipos de respuesta DEBEN ajustarse al ABNF `response-type`.

```abnf
response-type  = response-name *( SP response-name )
response-name  = 1*response-char
response-char  = "_" / DIGIT / ALPHA

## Definición de Códigos de Error Adicionales

En los casos en que las extensiones del protocolo (es decir, tipos de token de acceso, parámetros de extensión o tipos de concesión de extensión) requieran códigos de error adicionales para ser utilizados con la respuesta de error de concesión de código de autorización (Sección 4.1.2.1), la respuesta de error de concesión implícita (Sección 4.2.2.1), la respuesta de error de token (Sección 5.2) o la respuesta de error de acceso al recurso (Sección 7.2), dichos códigos de error PUEDEN ser definidos.

Los códigos de error de extensión DEBEN registrarse (siguiendo los procedimientos de la Sección 11.4) si la extensión con la que se utilizan conjuntamente es un tipo de token de acceso registrado, un parámetro de punto de acceso registrado o un tipo de concesión de extensión. Los códigos de error utilizados con extensiones no registradas PUEDEN registrarse.

Los códigos de error DEBEN ajustarse al ABNF `error` y DEBERÍAN estar prefijados por un nombre identificativo cuando sea posible. Por ejemplo, un error que identifique un valor inválido establecido en el parámetro de extensión "example" DEBERÍA llamarse "example_invalid".

```abnf
error      = 1*error-char
error-char = %x20-21 / %x23-5B / %x5D-7E

# Aplicaciones Nativas (Native Applications)

Las aplicaciones nativas son clientes instalados y ejecutados en el dispositivo utilizado por el propietario del recurso (por ejemplo, aplicaciones de escritorio, aplicaciones móviles nativas). Las aplicaciones nativas requieren consideraciones especiales relacionadas con la seguridad, las capacidades de la plataforma y la experiencia general del usuario final.

El punto de acceso de autorización requiere interacción entre el cliente y el agente de usuario del propietario del recurso. Las aplicaciones nativas pueden invocar un agente de usuario externo o incrustar un agente de usuario dentro de la aplicación. Por ejemplo:

* **Agente de usuario externo:** la aplicación nativa puede capturar la respuesta del servidor de autorización utilizando un URI de redirección con un esquema (*scheme*) registrado en el sistema operativo para invocar al cliente como controlador (*handler*), mediante el copiado y pegado manual de las credenciales, ejecutando un servidor web local, instalando una extensión del agente de usuario o proporcionando un URI de redirección que identifique un recurso alojado en un servidor bajo el control del cliente, el cual a su vez pone la respuesta a disposición de la aplicación nativa.

* **Agente de usuario embebido:** la aplicación nativa obtiene la respuesta comunicándose directamente con el agente de usuario embebido mediante el monitoreo de los cambios de estado emitidos durante la carga del recurso, o accediendo al almacenamiento de cookies del agente de usuario.

Al elegir entre un agente de usuario externo o embebido, los desarrolladores deben considerar lo siguiente:

* Un agente de usuario externo puede mejorar la tasa de finalización, ya que el propietario del recurso podría tener ya una sesión activa con el servidor de autorización, eliminando la necesidad de volver a autenticarse. Proporciona una experiencia de usuario y funcionalidad familiares. El propietario del recurso también puede confiar en las funciones o extensiones del agente de usuario para ayudar con la autenticación (por ejemplo, gestores de contraseñas, lectores de dispositivos de doble factor).

* Un agente de usuario embebido puede ofrecer una usabilidad mejorada, ya que elimina la necesidad de cambiar de contexto y abrir nuevas ventanas.

* Un agente de usuario embebido plantea un desafío de seguridad porque los propietarios de recursos se están autenticando en una ventana no identificada sin acceso a las protecciones visuales presentes en la mayoría de los agentes de usuario externos. Un agente de usuario embebido educa a los usuarios finales a confiar en solicitudes de autenticación no identificadas (facilitando la ejecución de ataques de *phishing*).

Al elegir entre el tipo de concesión implícita (*implicit grant*) y el tipo de concesión de código de autorización (*authorization code grant*), se debe considerar lo siguiente:

* Las aplicaciones nativas que utilizan el tipo de concesión de código de autorización DEBERÍAN hacerlo sin utilizar credenciales de cliente, debido a la incapacidad de la aplicación nativa para mantener la confidencialidad de dichas credenciales.

* Cuando se utiliza el flujo de tipo de concesión implícita, no se devuelve un token de actualización (*refresh token*), lo que requiere repetir el proceso de autorización una vez que el token de acceso expira.

# Consideraciones de Seguridad (Security Considerations)

Al ser un marco de trabajo (*framework*) flexible y extensible, las consideraciones de seguridad de OAuth dependen de muchos factores. Las siguientes secciones proporcionan a los implementadores pautas de seguridad enfocadas en los tres perfiles de cliente descritos en la Sección 2.1: aplicación web, aplicación basada en el agente de usuario (*user-agent-based application*) y aplicación nativa.

En {{OAuth-THREATMODEL}} se proporciona un modelo y análisis integral de seguridad de OAuth, así como los antecedentes para el diseño del protocolo.

## Autenticación del Cliente (Client Authentication)

El servidor de autorización establece credenciales de cliente con los clientes de aplicaciones web con el propósito de autenticar al cliente. Se recomienda al servidor de autorización considerar medios de autenticación de cliente más robustos que una contraseña de cliente. Los clientes de aplicaciones web DEBEN garantizar la confidencialidad de las contraseñas de cliente y otras credenciales de cliente.

El servidor de autorización NO DEBE emitir contraseñas de cliente u otras credenciales de cliente a clientes de aplicaciones nativas o aplicaciones basadas en el agente de usuario con el propósito de autenticar al cliente. El servidor de autorización PUEDE emitir una contraseña de cliente u otras credenciales para una instalación específica de un cliente de aplicación nativa en un dispositivo específico.

Cuando la autenticación del cliente no sea posible, el servidor de autorización DEBERÍA emplear otros medios para validar la identidad del cliente; por ejemplo, requiriendo el registro del URI de redirección del cliente o solicitando al propietario del recurso que confirme la identidad. Un URI de redirección válido no es suficiente para verificar la identidad del cliente al solicitar la autorización del propietario del recurso, pero puede utilizarse para evitar la entrega de credenciales a un cliente falso tras obtener la autorización del propietario del recurso.

El servidor de autorización debe considerar las implicaciones de seguridad de interactuar con clientes no autenticados y tomar medidas para limitar la exposición potencial de otras credenciales (por ejemplo, tokens de actualización o *refresh tokens*) emitidas a dichos clientes.

## Suplantación de Identidad del Cliente (Client Impersonation)

Un cliente malintencionado puede suplantar a otro cliente y obtener acceso a recursos protegidos si el cliente suplantado no mantiene, o es incapaz de mantener, la confidencialidad de sus credenciales de cliente.

El servidor de autorización DEBE autenticar al cliente siempre que sea posible. Si el servidor de autorización no puede autenticar al cliente debido a la naturaleza del mismo, el servidor de autorización DEBE requerir el registro de cualquier URI de redirección utilizado para recibir respuestas de autorización y DEBERÍA utilizar otros medios para proteger a los propietarios de recursos de dichos clientes potencialmente malintencionados. Por ejemplo, el servidor de autorización puede involucrar al propietario del recurso para ayudar a identificar al cliente y su origen.

El servidor de autorización DEBERÍA imponer una autenticación explícita del propietario del recurso y proporcionarle información sobre el cliente, el alcance (*scope*) solicitado y la duración de la autorización. Corresponde al propietario del recurso revisar la información en el contexto del cliente actual y autorizar o denegar la solicitud.

El servidor de autorización NO DEBERÍA procesar solicitudes de autorización repetidas automáticamente (sin la interacción activa del propietario del recurso) sin autenticar al cliente o confiar en otras medidas para garantizar que la solicitud repetida proviene del cliente original y no de un suplantador.

## Tokens de Acceso (Access Tokens)

Las credenciales de los tokens de acceso (así como cualquier atributo confidencial del token de acceso) DEBEN mantenerse confidenciales en tránsito y almacenamiento, y solo compartirse entre el servidor de autorización, los servidores de recursos para los cuales el token es válido y el cliente al que se le emitió el token. Las credenciales del token de acceso DEBEN transmitirse únicamente mediante TLS, como se describe en la Sección 1.6, con autenticación de servidor según lo definido por {{RFC2818}}.

Al utilizar el tipo de concesión implícita (*implicit grant type*), el token de acceso se transmite en el fragmento de la URI, lo que puede exponerlo a partes no autorizadas.

El servidor de autorización DEBE garantizar que los tokens de acceso no puedan ser generados, modificados o adivinados por partes no autorizadas para producir tokens de acceso válidos.

El cliente DEBERÍA solicitar tokens de acceso con el alcance mínimo necesario. El servidor de autorización DEBERÍA tener en cuenta la identidad del cliente al decidir cómo otorgar el alcance solicitado y PUEDE emitir un token de acceso con menos derechos de los solicitados.

Esta especificación no proporciona ningún método para que el servidor de recursos garantice que un token de acceso que le presenta un cliente determinado fue emitido a ese cliente por el servidor de autorización.

## Tokens de Actualización (Refresh Tokens)

Los servidores de autorización PUEDEN emitir tokens de actualización a clientes de aplicaciones web y clientes de aplicaciones nativas.

Los tokens de actualización DEBEN mantenerse confidenciales en tránsito y almacenamiento, y compartirse únicamente entre el servidor de autorización y el cliente al que se le emitieron. El servidor de autorización DEBE mantener el vínculo (*binding*) entre un token de actualización y el cliente al que fue emitido. Los tokens de actualización DEBEN transmitirse únicamente mediante TLS, como se describe en la Sección 1.6, con autenticación de servidor según lo definido por {{RFC2818}}.

El servidor de autorización DEBE verificar el vínculo entre el token de actualización y la identidad del cliente siempre que la identidad del cliente pueda ser autenticada. Cuando la autenticación del cliente no sea posible, el servidor de autorización DEBERÍA implementar otros medios para detectar el abuso de los tokens de actualización.

Por ejemplo, el servidor de autorización podría emplear la rotación de tokens de actualización (*refresh token rotation*), en la cual se emite un nuevo token de actualización con cada respuesta de renovación de token de acceso. El token de actualización anterior se invalida pero el servidor de autorización lo conserva. Si un token de actualización se ve comprometido y es utilizado posteriormente tanto por el atacante como por el cliente legítimo, uno de ellos presentará un token de actualización invalidado, lo que informará al servidor de autorización sobre la brecha de seguridad.

El servidor de autorización DEBE garantizar que los tokens de actualización no puedan ser generados, modificados o adivinados por partes no autorizadas para producir tokens de actualización válidos.

## Códigos de Autorización (Authorization Codes)

La transmisión de los códigos de autorización DEBERÍA realizarse a través de un canal seguro, y el cliente DEBERÍA requerir el uso de TLS con su URI de redirección si dicha URI identifica un recurso de red. Dado que los códigos de autorización se transmiten a través de redirecciones del agente de usuario, podrían ser divulgados potencialmente a través del historial del agente de usuario y los encabezados HTTP *Referer*.

Los códigos de autorización operan como credenciales al portador (*bearer credentials*) en texto plano, utilizadas para verificar que el propietario del recurso que otorgó la autorización en el servidor de autorización es el mismo propietario del recurso que regresa al cliente para completar el proceso. Por lo tanto, si el cliente depende del código de autorización para su propia autenticación del propietario del recurso, el punto de acceso de redirección del cliente DEBE requerir el uso de TLS.

Los códigos de autorización DEBEN ser de corta duración y de un solo uso. Si el servidor de autorización observa múltiples intentos de intercambiar un código de autorización por un token de acceso, el servidor de autorización DEBERÍA intentar revocar todos los tokens de acceso ya otorgados basándose en el código de autorización comprometido.

Si el cliente puede ser autenticado, los servidores de autorización DEBEN autenticar al cliente y garantizar que el código de autorización fue emitido a ese mismo cliente.

## Manipulación del URI de Redirección del Código de Autorización (Authorization Code Redirection URI Manipulation)

Al solicitar la autorización utilizando el tipo de concesión de código de autorización (*authorization code grant type*), el cliente puede especificar un URI de redirección mediante el parámetro "redirect_uri". Si un atacante puede manipular el valor del URI de redirección, puede provocar que el servidor de autorización redirija al agente de usuario del propietario del recurso a un URI bajo el control del atacante con el código de autorización.

Un atacante puede crear una cuenta en un cliente legítimo e iniciar el flujo de autorización. Cuando el agente de usuario del atacante es enviado al servidor de autorización para otorgar el acceso, el atacante toma el URI de autorización proporcionado por el cliente legítimo y reemplaza el URI de redirección del cliente por un URI bajo el control del atacante. Luego, el atacante engaña a la víctima para que siga el enlace manipulado para autorizar el acceso al cliente legítimo.

Una vez en el servidor de autorización, a la víctima se le presenta una solicitud normal y válida en nombre de un cliente legítimo y confiable, y autoriza la solicitud. La víctima es entonces redirigida a un punto de acceso bajo el control del atacante con el código de autorización. El atacante completa el flujo de autorización enviando el código de autorización al cliente utilizando el URI de redirección original proporcionado por el cliente. El cliente intercambia el código de autorización por un token de acceso y lo vincula a la cuenta de cliente del atacante, quien ahora puede obtener acceso a los recursos protegidos autorizados por la víctima (a través del cliente).

Para prevenir tal ataque, el servidor de autorización DEBE garantizar que el URI de redirección utilizado para obtener el código de autorización sea idéntico al URI de redirección proporcionado al intercambiar el código de autorización por un token de acceso. El servidor de autorización DEBE exigir a los clientes públicos y DEBERÍA exigir a los clientes confidenciales que registren sus URIs de redirección. Si se proporciona un URI de redirección en la solicitud, el servidor de autorización DEBE validarlo contra el valor registrado.

## Credenciales de Contraseña del Propietario del Recurso (Resource Owner Password Credentials)

El tipo de concesión de credenciales de contraseña del propietario del recurso (*resource owner password credentials*) se utiliza a menudo por razones de legado o migración. Reduce el riesgo general de que el cliente almacene nombres de usuario y contraseñas, pero no elimina la necesidad de exponer credenciales altamente privilegiadas al cliente.

Este tipo de concesión conlleva un riesgo mayor que otros tipos de concesión porque mantiene el "anti-patrón" de contraseña que este protocolo busca evitar. El cliente podría abusar de la contraseña, o la contraseña podría divulgarse involuntariamente a un atacante (por ejemplo, a través de archivos de registro u otros registros mantenidos por el cliente).

Además, debido a que el propietario del recurso no tiene control sobre el proceso de autorización (la participación del propietario del recurso termina cuando entrega sus credenciales al cliente), el cliente puede obtener tokens de acceso con un alcance más amplio de lo deseado por el propietario del recurso. El servidor de autorización debe considerar el alcance y la vida útil de los tokens de acceso emitidos a través de este tipo de concesión.

El servidor de autorización y el cliente DEBERÍAN minimizar el uso de este tipo de concesión y utilizar otros tipos de concesión siempre que sea posible.

## Confidencialidad de la Solicitud (Request Confidentiality)

Los tokens de acceso, los tokens de actualización, las contraseñas del propietario del recurso y las credenciales del cliente NO DEBEN transmitirse en claro. Los códigos de autorización NO DEBERÍAN transmitirse en claro.

Los parámetros "state" y "scope" NO DEBERÍAN incluir información sensible del cliente o del propietario del recurso en texto plano, ya que pueden transmitirse por canales inseguros o almacenarse de forma insegura.

## Garantizar la Autenticidad de los Puntos de Acceso (Ensuring Endpoint Authenticity)

Para prevenir ataques de hombre en el medio (*man-in-the-middle*), el servidor de autorización DEBE requerir el uso de TLS con autenticación de servidor, según lo definido por {{RFC2818}}, para cualquier solicitud enviada a los puntos de acceso de autorización y de token. El cliente DEBE validar el certificado TLS del servidor de autorización según lo definido por {{RFC6125}} y de acuerdo con sus requisitos para la autenticación de identidad del servidor.

## Ataques de Adivinación de Credenciales (Credentials-Guessing Attacks)

El servidor de autorización DEBE evitar que los atacantes adivinen tokens de acceso, códigos de autorización, tokens de actualización, contraseñas de propietarios de recursos y credenciales de clientes.

La probabilidad de que un atacante adivine los tokens generados (y otras credenciales que no están destinadas a ser manejadas por usuarios finales) DEBE ser menor o igual a $2^{-128}$ y DEBERÍA ser menor o igual a $2^{-160}$.

El servidor de autorización DEBE utilizar otros medios para proteger las credenciales destinadas al uso de los usuarios finales.

## Ataques de Phishing (Phishing Attacks)

El despliegue generalizado de este y otros protocolos similares puede provocar que los usuarios finales se habitúen a la práctica de ser redirigidos a sitios web donde se les pide que introduzcan sus contraseñas. Si los usuarios finales no tienen cuidado al verificar la autenticidad de estos sitios web antes de introducir sus credenciales, será posible que los atacantes exploten esta práctica para robar las contraseñas de los propietarios de los recursos.

Los proveedores de servicios deben intentar educar a los usuarios finales sobre los riesgos que plantean los ataques de *phishing* y deben proporcionar mecanismos que faciliten a los usuarios finales la confirmación de la autenticidad de sus sitios. Los desarrolladores de clientes deben considerar las implicaciones de seguridad de la forma en que interactúan con el agente de usuario (por ejemplo, externo o embebido) y la capacidad del usuario final para verificar la autenticidad del servidor de autorización.

Para reducir el riesgo de ataques de *phishing*, los servidores de autorización DEBEN exigir el uso de TLS en cada punto de acceso utilizado para la interacción con el usuario final.

## Falsificación de Petición en Sitios Cruzados (CSRF) (Cross-Site Request Forgery)

La falsificación de petición en sitios cruzados (*Cross-site request forgery* o CSRF) es un exploit en el que un atacante provoca que el agente de usuario de una víctima (usuario final) siga un URI malicioso (por ejemplo, proporcionado al agente de usuario como un enlace engañoso, una imagen o una redirección) hacia un servidor que confía en dicho agente (generalmente establecido mediante la presencia de una cookie de sesión válida).

Un ataque CSRF contra el URI de redirección del cliente permite a un atacante inyectar su propio código de autorización o token de acceso, lo que puede dar como resultado que el cliente utilice un token de acceso asociado con los recursos protegidos del atacante en lugar de los de la víctima (por ejemplo, guardar la información de la cuenta bancaria de la víctima en un recurso protegido controlado por el atacante).

El cliente DEBE implementar protección CSRF para su URI de redirección. Esto se logra típicamente requiriendo que cualquier solicitud enviada al punto de acceso del URI de redirección incluya un valor que vincule la solicitud con el estado autenticado del agente de usuario (por ejemplo, un hash de la cookie de sesión utilizada para autenticar al agente de usuario). El cliente DEBERÍA utilizar el parámetro de solicitud "state" para entregar este valor al servidor de autorización al realizar una solicitud de autorización.

Una vez obtenida la autorización del usuario final, el servidor de autorización redirige el agente de usuario del usuario final de vuelta al cliente con el valor de vinculación requerido contenido en el parámetro "state". El valor de vinculación permite al cliente verificar la validez de la solicitud comparando dicho valor con el estado autenticado del agente de usuario. El valor de vinculación utilizado para la protección CSRF DEBE contener un valor que no se pueda adivinar (como se describe en la Sección 10.10), y el estado autenticado del agente de usuario (por ejemplo, cookie de sesión, almacenamiento local HTML5) DEBE mantenerse en una ubicación accesible solo para el cliente y el agente de usuario (es decir, protegido por la política del mismo origen o *same-origin policy*).

Un ataque CSRF contra el punto de acceso de autorización del servidor de autorización puede dar lugar a que un atacante obtenga la autorización del usuario final para un cliente malicioso sin involucrar ni alertar al usuario final.

El servidor de autorización DEBE implementar protección CSRF para su punto de acceso de autorización y garantizar que un cliente malicioso no pueda obtener la autorización sin el conocimiento y el consentimiento explícito del propietario del recurso.

## Clickjacking

En un ataque de *clickjacking*, un atacante registra un cliente legítimo y luego construye un sitio malicioso en el que carga la página web del punto de acceso de autorización del servidor de autorización en un iframe transparente, superpuesto a un conjunto de botones ficticios cuidadosamente colocados directamente debajo de botones importantes en la página de autorización. Cuando un usuario final hace clic en un botón visible engañoso, en realidad está haciendo clic en un botón invisible en la página de autorización (como un botón de "Autorizar"). Esto permite a un atacante engañar a un propietario de recurso para que conceda acceso a su cliente sin el conocimiento del usuario final.

Para prevenir esta forma de ataque, las aplicaciones nativas DEBERÍAN utilizar navegadores externos en lugar de incrustar navegadores dentro de la aplicación al solicitar la autorización del usuario final. Para la mayoría de los navegadores más modernos, el servidor de autorización puede imponer la restricción de iframes utilizando el encabezado (no estándar) "x-frame-options". Este encabezado puede tener dos valores, "deny" (denegar) y "sameorigin" (mismo origen), que bloquearán cualquier enmarcado, o el enmarcado por sitios con un origen diferente, respectivamente. Para navegadores más antiguos, se pueden utilizar técnicas de *frame-busting* mediante JavaScript, aunque pueden no ser efectivas en todos los navegadores.

## Inyección de Código y Validación de Entradas (Code Injection and Input Validation)

Un ataque de inyección de código ocurre cuando una entrada u otra variable externa es utilizada por una aplicación sin ser saneada, provocando una modificación en la lógica de la aplicación. Esto puede permitir a un atacante obtener acceso al dispositivo de la aplicación o a sus datos, causar una denegación de servicio o introducir una amplia gama de efectos secundarios maliciosos.

El servidor de autorización y el cliente DEBEN sanear (y validar cuando sea posible) cualquier valor recibido; en particular, el valor de los parámetros "state" y "redirect_uri".

## Redireccionadores Abiertos (Open Redirectors)

El servidor de autorización, el punto de acceso de autorización y el punto de acceso de redirección del cliente pueden estar mal configurados y operar como redireccionadores abiertos. Un redireccionador abierto es un punto de acceso que utiliza un parámetro para redirigir automáticamente a un agente de usuario a la ubicación especificada por el valor del parámetro sin ninguna validación.

Los redireccionadores abiertos pueden utilizarse en ataques de *phishing*, o por un atacante para lograr que los usuarios finales visiten sitios maliciosos utilizando el componente de autoridad de la URI de un destino familiar y confiable. Además, si el servidor de autorización permite al cliente registrar solo una parte de la URI de redirección, un atacante puede utilizar un redireccionador abierto operado por el cliente para construir una URI de redirección que supere la validación del servidor de autorización, pero que envíe el código de autorización o el token de acceso a un punto de acceso bajo el control del atacante.

## Uso Indebido del Token de Acceso para Suplantar al Propietario del Recurso en el Flujo Implícito (Misuse of Access Token to Impersonate Resource Owner in Implicit Flow)

Para los clientes públicos que utilizan flujos implícitos (*implicit flows*), esta especificación no proporciona ningún método para que el cliente determine a qué cliente se le emitió un token de acceso.

Un propietario de recurso puede delegar voluntariamente el acceso a un recurso otorgando un token de acceso al cliente malicioso de un atacante. Esto puede deberse al *phishing* o a algún otro pretexto. Un atacante también puede robar un token mediante algún otro mecanismo. Posteriormente, el atacante puede intentar suplantar al propietario del recurso proporcionando el token de acceso a un cliente público legítimo.

En el flujo implícito (response_type=token), el atacante puede cambiar fácilmente el token en la respuesta del servidor de autorización, reemplazando el token de acceso real por el emitido previamente al atacante.

Los servidores que se comunican con aplicaciones nativas y que dependen de que se les pase un token de acceso por el canal secundario (*back channel*) para identificar al usuario del cliente pueden verse comprometidos de manera similar por un atacante que cree una aplicación comprometida capaz de inyectar tokens de acceso robados arbitrarios.

Cualquier cliente público que asuma que solo el propietario del recurso puede presentarle un token de acceso válido para el recurso es vulnerable a este tipo de ataque.

Este tipo de ataque puede exponer al atacante (cliente malicioso) información sobre el propietario del recurso en el cliente legítimo. Esto también permitirá al atacante realizar operaciones en el cliente legítimo con los mismos permisos que el propietario del recurso que otorgó originalmente el token de acceso o el código de autorización.

La autenticación de los propietarios de recursos ante los clientes está fuera del alcance de esta especificación. Cualquier especificación que utilice el proceso de autorización como una forma de autenticación delegada del usuario final ante el cliente (por ejemplo, servicios de inicio de sesión de terceros) NO DEBE utilizar el flujo implícito sin mecanismos de seguridad adicionales que permitan al cliente determinar si el token de acceso fue emitido para su uso (por ejemplo, restringiendo la audiencia o *audience-restricting* del token de acceso).


# Consideraciones de la IANA

## Registro de Tipos de Token de Acceso OAuth (OAuth Access Token Types Registry)

Esta especificación establece el registro de Tipos de Token de Acceso OAuth (OAuth Access Token Types registry).

Los tipos de token de acceso se registran mediante el proceso de "Especificación Requerida" ({{RFC5226}}) tras un período de revisión de dos semanas en la lista de correo oauth-ext-review@ietf.org, bajo el asesoramiento de uno o más Expertos Designados (Designated Experts). No obstante, para permitir la asignación de valores antes de su publicación, el Experto o Expertos Designados pueden aprobar el registro una vez que estén satisfechos de que dicha especificación será publicada.

Las solicitudes de registro deben enviarse a la lista de correo oauth-ext-review@ietf.org para su revisión y comentarios, con un asunto apropiado (por ejemplo, "Request for access token type: ejemplo").

Dentro del período de revisión, el Experto o Expertos Designados aprobarán o denegarán la solicitud de registro, comunicando esta decisión a la lista de revisión y a la IANA. Las denegaciones deben incluir una explicación y, si procede, sugerencias sobre cómo lograr que la solicitud sea exitosa.

La IANA solo debe aceptar actualizaciones del registro provenientes del Experto o Expertos Designados y debe dirigir todas las solicitudes de registro a la lista de correo de revisión.

### Plantilla de Registro (Registration Template)

Nombre del tipo:
: El nombre solicitado (por ejemplo, "ejemplo").

Parámetros Adicionales de Respuesta del Punto de Acceso de Token (Token Endpoint):
: Parámetros de respuesta adicionales devueltos junto con el parámetro "access_token". Los nuevos parámetros DEBEN registrarse por separado en el registro de Parámetros OAuth, tal como se describe en la Sección 11.2.

Esquema(s) de Autenticación HTTP:
: El nombre o nombres del esquema de autenticación HTTP, si los hay, utilizados para autenticar solicitudes a recursos protegidos utilizando tokens de acceso de este tipo.

Controlador de cambios:
: Para los RFC de la vía de estándares (Standards Track), indicar "IETF". Para otros, proporcionar el nombre de la parte responsable. También se pueden incluir otros detalles (por ejemplo, dirección postal, dirección de correo electrónico, URI de la página de inicio).

Documento(s) de especificación:
: Referencia al documento o documentos que especifican el parámetro, incluyendo preferiblemente una URI que pueda utilizarse para obtener una copia de los mismos. También se puede incluir una indicación de las secciones pertinentes, aunque no es obligatorio.

## Registro de Parámetros OAuth

Esta especificación establece el registro de Parámetros OAuth.

Los parámetros adicionales para su inclusión en la solicitud del punto de acceso de autorización, la respuesta del punto de acceso de autorización, la solicitud del punto de acceso de token o la respuesta del punto de acceso de token se registran mediante el proceso de "Especificación Requerida" ({{RFC5226}}) tras un período de revisión de dos semanas en la lista de correo oauth-ext-review@ietf.org, bajo el asesoramiento de uno o más Expertos Designados. No obstante, para permitir la asignación de valores antes de su publicación, el Experto o Expertos Designados pueden aprobar el registro una vez que estén satisfechos de que dicha especificación será publicada.

Las solicitudes de registro deben enviarse a la lista de correo oauth-ext-review@ietf.org para su revisión y comentarios, con un asunto apropiado (por ejemplo, "Request for parameter: ejemplo").

Dentro del período de revisión, el Experto o Expertos Designados aprobarán o denegarán la solicitud de registro, comunicando esta decisión a la lista de revisión y a la IANA. Las denegaciones deben incluir una explicación y, si procede, sugerencias sobre cómo lograr que la solicitud sea exitosa.

La IANA solo debe aceptar actualizaciones del registro provenientes del Experto o Expertos Designados y debe dirigir todas las solicitudes de registro a la lista de correo de revisión.

### Plantilla de Registro

Nombre del parámetro:
: El nombre solicitado (por ejemplo, "ejemplo").

Ubicación de uso del parámetro:
: La ubicación o ubicaciones donde se puede utilizar el parámetro. Las ubicaciones posibles son: solicitud de autorización, respuesta de autorización, solicitud de token o respuesta de token.

Controlador de cambios:
: Para los RFC de la vía de estándares (Standards Track), indicar "IETF". Para otros, proporcionar el nombre de la parte responsable. También se pueden incluir otros detalles (por ejemplo, dirección postal, dirección de correo electrónico, URI de la página de inicio).

Documento(s) de especificación:
: Referencia al documento o documentos que especifican el parámetro, incluyendo preferiblemente una URI que pueda utilizarse para obtener una copia de los mismos. También se puede incluir una indicación de las secciones pertinentes, aunque no es obligatorio.

### Contenido Inicial del Registro

Los contenidos iniciales del registro de Parámetros OAuth son:

* Nombre del parámetro: client_id
  Ubicación de uso: solicitud de autorización, solicitud de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: client_secret
  Ubicación de uso: solicitud de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: response_type
  Ubicación de uso: solicitud de autorización
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: redirect_uri
  Ubicación de uso: solicitud de autorización, solicitud de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: scope
  Ubicación de uso: solicitud de autorización, respuesta de autorización, solicitud de token, respuesta de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: state
  Ubicación de uso: solicitud de autorización, respuesta de autorización
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: code
  Ubicación de uso: respuesta de autorización, solicitud de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: error_description
  Ubicación de uso: respuesta de autorización, respuesta de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: error_uri
  Ubicación de uso: respuesta de autorización, respuesta de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: grant_type
  Ubicación de uso: solicitud de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: access_token
  Ubicación de uso: respuesta de autorización, respuesta de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: token_type
  Ubicación de uso: respuesta de autorización, respuesta de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: expires_in
  Ubicación de uso: respuesta de autorización, respuesta de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: username
  Ubicación de uso: solicitud de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: password
  Ubicación de uso: solicitud de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del parámetro: refresh_token
  Ubicación de uso: solicitud de token, respuesta de token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

## Registro de Tipos de Respuesta del Punto de Acceso de Autorización OAuth 

(OAuth Authorization Endpoint Response Types Registry)

Esta especificación establece el registro de Tipos de Respuesta del Punto de Acceso de Autorización OAuth.

Los tipos de respuesta adicionales para su uso con el punto de acceso de autorización se registran mediante el proceso de "Especificación Requerida" ({{RFC5226}}) tras un período de revisión de dos semanas en la lista de correo oauth-ext-review@ietf.org, bajo el asesoramiento de uno o más Expertos Designados. No obstante, para permitir la asignación de valores antes de su publicación, el Experto o Expertos Designados pueden aprobar el registro una vez que estén satisfechos de que dicha especificación será publicada.

Las solicitudes de registro deben enviarse a la lista de correo oauth-ext-review@ietf.org para su revisión y comentarios, con un asunto apropiado (por ejemplo, "Request for response type: ejemplo").

Dentro del período de revisión, el Experto o Expertos Designados aprobarán o denegarán la solicitud de registro, comunicando esta decisión a la lista de revisión y a la IANA. Las denegaciones deben incluir una explicación y, si procede, sugerencias sobre cómo lograr que la solicitud sea exitosa.

La IANA solo debe aceptar actualizaciones del registro provenientes del Experto o Expertos Designados y debe dirigir todas las solicitudes de registro a la lista de correo de revisión.

### Plantilla de Registro

Nombre del tipo de respuesta:
: El nombre solicitado (por ejemplo, "ejemplo").

Controlador de cambios:
: Para los RFC de la vía de estándares (Standards Track), indicar "IETF". Para otros, proporcionar el nombre de la parte responsable. También se pueden incluir otros detalles (por ejemplo, dirección postal, dirección de correo electrónico, URI de la página de inicio).

Documento(s) de especificación:
: Referencia al documento o documentos que especifican el tipo, incluyendo preferiblemente una URI que pueda utilizarse para obtener una copia de los mismos. También se puede incluir una indicación de las secciones pertinentes, aunque no es obligatorio.

### Contenido Inicial del Registro

Los contenidos iniciales del registro de Tipos de Respuesta del Punto de Acceso de Autorización OAuth son:

* Nombre del tipo de respuesta: code
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

* Nombre del tipo de respuesta: token
  Controlador de cambios: IETF
  Documento(s) de especificación: RFC 6749

## Registro de Errores de Extensiones OAuth

Esta especificación establece el registro de Errores de Extensiones OAuth.

Los códigos de error adicionales utilizados junto con otras extensiones del protocolo (es decir, tipos de concesión de extensión, tipos de token de acceso o parámetros de extensión) se registran mediante el proceso de "Especificación Requerida" ({{RFC5226}}) tras un período de revisión de dos semanas en la lista de correo oauth-ext-review@ietf.org, bajo el asesoramiento de uno o más Expertos Designados. No obstante, para permitir la asignación de valores antes de su publicación, el Experto o Expertos Designados pueden aprobar el registro una vez que estén satisfechos de que dicha especificación será publicada.

Las solicitudes de registro deben enviarse a la lista de correo oauth-ext-review@ietf.org para su revisión y comentarios, con un asunto apropiado (por ejemplo, "Request for error code: ejemplo").

Dentro del período de revisión, el Experto o Expertos Designados aprobarán o denegarán la solicitud de registro, comunicando esta decisión a la lista de revisión y a la IANA. Las denegaciones deben incluir una explicación y, si procede, sugerencias sobre cómo lograr que la solicitud sea exitosa.

La IANA solo debe aceptar actualizaciones del registro provenientes del Experto o Expertos Designados y debe dirigir todas las solicitudes de registro a la lista de correo de revisión.

### Plantilla de Registro

Nombre del error:
: El nombre solicitado (por ejemplo, "ejemplo"). Los valores para el nombre del error NO DEBEN incluir caracteres fuera del conjunto %x20-21 / %x23-5B / %x5D-7E.

Ubicación de uso del error:
: La ubicación o ubicaciones donde se puede utilizar el error. Las ubicaciones posibles son: respuesta de error de concesión de código de autorización (Sección 4.1.2.1), respuesta de error de concesión implícita (Sección 4.2.2.1), respuesta de error de token (Sección 5.2) o respuesta de error de acceso al recurso (Sección 7.2).

Extensión de protocolo relacionada (Related protocol extension):
: El nombre del tipo de concesión de extensión, tipo de token de acceso o parámetro de extensión con el que se utiliza el código de error.

Controlador de cambios:
: Para los RFC de la vía de estándares (Standards Track), indicar "IETF". Para otros, proporcionar el nombre de la parte responsable. También se pueden incluir otros detalles (por ejemplo, dirección postal, dirección de correo electrónico, URI de la página de inicio).

Documento(s) de especificación:
: Referencia al documento o documentos que especifican el código de error, incluyendo preferiblemente una URI que pueda utilizarse para obtener una copia de los mismos. También se puede incluir una indicación de las secciones pertinentes, aunque no es obligatorio.

--- back

# Sintaxis de la Formulación Backus-Naur Aumentada (ABNF)
{:anchor="appendice-abnf"}

Esta sección proporciona descripciones de la sintaxis en la Formulación Backus-Naur Aumentada (ABNF) para los elementos definidos en esta especificación utilizando la notación de [RFC5234]. El ABNF a continuación se define en términos de puntos de código Unicode [W3C.REC-xml-20081126]; estos caracteres se codifican típicamente en UTF-8. Los elementos se presentan en el orden en que fueron definidos.

Algunas de las definiciones que siguen utilizan la definición de "URI-reference" de [RFC3986].

Algunas de las definiciones que siguen utilizan estas definiciones comunes:

~~~ abnf
VSCHAR             = %x20-7E
NQCHAR             = %x21 / %x23-5B / %x5D-7E
NQSCHAR            = %x20-21 / %x23-5B / %x5D-7E
UNICODECHARNOCRLF  = %x09 / %x20-7E / %x80-D7FF /
                     %xE000-FFFD / %x10000-10FFFF
~~~

(La definición de UNICODECHARNOCRLF se basa en la definición de Char en la Sección 2.2 de [W3C.REC-xml-20081126], pero omitiendo los caracteres de retorno de carro y salto de línea).

## Sintaxis de "client_id"

El elemento "client_id" se define en la Sección 2.3.1:

~~~ abnf
client-id     = *VSCHAR
~~~

## Sintaxis de "client_secret"

El elemento "client_secret" se define en la Sección 2.3.1:

~~~ abnf
client-secret = *VSCHAR
~~~

## Sintaxis de "response_type"

El elemento "response_type" se define en las Secciones 3.1.1 y 8.4:

~~~ abnf
response-type = response-name *( SP response-name )
response-name = 1*response-char
response-char = "_" / DIGIT / ALPHA
~~~

## Sintaxis de "scope"

El elemento "scope" se define en la Sección 3.3:

~~~ abnf
scope       = scope-token *( SP scope-token )
scope-token = 1*NQCHAR
~~~

## Sintaxis de "state"

El elemento "state" se define en las Secciones 4.1.1, 4.1.2, 4.1.2.1, 4.2.1, 4.2.2 y 4.2.2.1:

~~~ abnf
state      = 1*VSCHAR
~~~

## Sintaxis de "redirect_uri"

El elemento "redirect_uri" se define en las Secciones 4.1.1, 4.1.3 y 4.2.1:

~~~ abnf
redirect-uri      = URI-reference
~~~

## Sintaxis de "error"

El elemento "error" se define en las Secciones 4.1.2.1, 4.2.2.1, 5.2, 7.2 y 8.5:

~~~ abnf
error             = 1*NQSCHAR
~~~

## Sintaxis de "error_description"

El elemento "error_description" se define en las Secciones 4.1.2.1, 4.2.2.1, 5.2 y 7.2:

~~~ abnf
error-description = 1*NQSCHAR
~~~

##Sintaxis de "error_uri"

El elemento "error_uri" se define en las Secciones 4.1.2.1, 4.2.2.1, 5.2 y 7.2:

~~~ abnf
error-uri         = URI-reference
~~~

## Sintaxis de "grant_type"

El elemento "grant_type" se define en las Secciones 4.1.3, 4.3.2, 4.4.2, 4.5 y 6:

~~~ abnf
grant-type = grant-name / URI-reference
grant-name = 1*name-char
name-char  = "-" / "." / "_" / DIGIT / ALPHA
~~~

## Sintaxis de "code"

El elemento "code" se define en la Sección 4.1.3:

~~~ abnf
code       = 1*VSCHAR
~~~

## Sintaxis de "access_token"

El elemento "access_token" se define en las Secciones 4.2.2 y 5.1:

~~~ abnf
access-token = 1*VSCHAR
~~~

## Sintaxis de "token_type"

El elemento "token_type" se define en las Secciones 4.2.2, 5.1 y 8.1:

~~~ abnf
token-type = type-name / URI-reference
type-name  = 1*name-char
name-char  = "-" / "." / "_" / DIGIT / ALPHA
~~~

## Sintaxis de "expires_in"

El elemento "expires_in" se define en las Secciones 4.2.2 y 5.1:

~~~ abnf
expires-in = 1*DIGIT
~~~

## Sintaxis de "username"

El elemento "username" se define en la Sección 4.3.2:

~~~ abnf
username = *UNICODECHARNOCRLF
~~~

## Sintaxis de "password"

El elemento "password" se define en la Sección 4.3.2:

~~~ abnf
password = *UNICODECHARNOCRLF
~~~

## Sintaxis de "refresh_token"

El elemento "refresh_token" se define en las Secciones 5.1 y 6:

~~~ abnf
refresh-token = 1*VSCHAR
~~~

## Sintaxis de Parámetros de Endpoint

La sintaxis para nuevos parámetros de endpoint se define en la Sección 8.2:

~~~ abnf
param-name = 1*name-char
name-char  = "-" / "." / "_" / DIGIT / ALPHA
~~~

# Uso del tipo de medio application/x-www-form-urlencoded
{:anchor="appendice-tipo-medio-application"}

Al momento de la publicación de esta especificación, el tipo de medio "application/x-www-form-urlencoded" estaba definido en la Sección 17.13.4 de [W3C.REC-html401-19991224], pero no estaba registrado en el registro de Tipos de Medios MIME de la IANA (<http://www.iana.org/assignments/media-types>). Además, dicha definición es incompleta, ya que no considera caracteres que no sean US-ASCII.

Para abordar esta deficiencia al generar cargas útiles (payloads) utilizando este tipo de medio, los nombres y valores DEBEN codificarse primero utilizando el esquema de codificación de caracteres UTF-8 [RFC3629]; la secuencia de octetos resultante debe codificarse posteriormente utilizando las reglas de escape definidas en [W3C.REC-html401-19991224].

Al analizar (parsing) datos de una carga útil que utiliza este tipo de medio, los nombres y valores resultantes de revertir la codificación de nombre/valor deben ser tratados, en consecuencia, como secuencias de octetos para ser decodificados utilizando el esquema de codificación de caracteres UTF-8.

Por ejemplo, el valor que consta de los seis puntos de código Unicode:
1. U+0020 (ESPACIO)
2. U+0025 (SIGNO DE PORCENTAJE)
3. U+0026 (AMPERSAND)
4. U+002B (SIGNO MÁS)
5. U+00A3 (SIGNO DE LIBRA)
6. U+20AC (SIGNO DE EURO)

Se codificaría en la siguiente secuencia de octetos (usando notación hexadecimal):

~~~
20 25 26 2B C2 A3 E2 82 AC
~~~

Y luego se representaría en la carga útil como:

~~~
+%25%26%2B%C2%A3%E2%82%AC
~~~

# Agradecimientos
{:anchor="appendice-agradecimientos"}

La especificación inicial del protocolo OAuth 2.0 fue editada por David Recordon, basándose en dos publicaciones previas: la especificación comunitaria OAuth 1.0 {{RFC5849}} y OAuth WRAP (OAuth Web Resource Authorization Profiles) {{OAuth-WRAP}}. Eran Hammer editó posteriormente muchos de los borradores intermedios que evolucionaron hasta convertirse en este RFC. La sección de Consideraciones de Seguridad (The Security Considerations section) fue redactada por Torsten Lodderstedt, Mark McGloin, Phil Hunt, Anthony Nadalin y John Bradley. La sección sobre el uso del tipo de medio "application/x-www-form-urlencoded" fue redactada por Julian Reschke. La sección ABNF fue redactada por Michael B. Jones.

La especificación comunitaria de OAuth 1.0 fue editada por Eran Hammer y sus autores fueron Mark Atwood, Dirk Balfanz, Darren Bounds, Richard M. Conlan, Blaine Cook, Leah Culver, Breno de Medeiros, Brian Eaton, Kellan Elliott-McCrea, Larry Halff, Eran Hammer, Ben Laurie, Chris Messina, John Panzer, Sam Quigley, David Recordon, Eran Sandler, Jonathan Sergent, Todd Sieling, Brian Slesinsky y Andy Smith.

La especificación OAuth WRAP fue editada por Dick Hardt y sus autores fueron Brian Eaton, Yaron Y. Goland, Dick Hardt y Allen Tom.

Esta especificación es el trabajo del Grupo de Trabajo de OAuth, el cual incluye a docenas de participantes activos y dedicados. En particular, las siguientes personas contribuyeron con ideas, comentarios y redacción que dieron forma y constituyeron la especificación final:

Michael Adams, Amanda Anganes, Andrew Arnott, Dirk Balfanz, Aiden Bell, John Bradley, Marcos Caceres, Brian Campbell, Scott Cantor, Blaine Cook, Roger Crew, Leah Culver, Bill de hOra, Andre DeMarre, Brian Eaton, Wesley Eddy, Wolter Eldering, Brian Ellin, Igor Faynberg, George Fletcher, Tim Freeman, Luca Frosini, Evan Gilbert, Yaron Y. Goland, Brent Goldman, Kristoffer Gronowski, Eran Hammer, Dick Hardt, Justin Hart, Craig Heath, Phil Hunt, Michael B. Jones, Terry Jones, John Kemp, Mark Kent, Raffi Krikorian, Chasen Le Hara, Rasmus Lerdorf, Torsten Lodderstedt, Hui-Lan Lu, Casey Lucas, Paul Madsen, Alastair Mair, Eve Maler, James Manger, Mark McGloin, Laurence Miao, William Mills, Chuck Mortimore, Anthony Nadalin, Julian Reschke, Justin Richer, Peter Saint-Andre, Nat Sakimura, Rob Sayre, Marius Scurtescu, Naitik Shah, Luke Shepard, Vlad Skvortsov, Justin Smith, Haibin Song, Niv Steingarten, Christian Stuebner, Jeremy Suriel, Paul Tarjan, Christopher Thomas, Henry S. Thompson, Allen Tom, Franklin Tse, Nick Walker, Shane Weeden, and Skylar Woodward.
   
Este documento fue producido bajo la presidencia de Blaine Cook, Peter Saint-Andre, Hannes Tschofenig, Barry Leiba y Derek Atkins. Los directores de área incluyeron a Lisa Dusseault, Peter Saint-Andre y Stephen Farrell.

# Notas del Traductor
{:anchor="appendice-notas-traductor"}

Esta es una traducción no oficial del RFC 6749. El objetivo es facilitar la comprensión del framework OAuth 2.0 en habla hispana. Para garantizar la precisión técnica, se mantienen los términos originales en inglés entre paréntesis conforme a las siguientes aclaraciones:

Table: Glosario de términos y aclaraciones de traducción

| Término Original | Traducción y Notas |
|:-----------------|:-------------------|
| Authorization Server | Servidor de autorización (Authorization Server) |
| Client | Cliente (la aplicación que solicita el acceso) |
| Framework | Marco de trabajo (framework) |
| Obsoletes | Deja obsoleto (indica que esta versión reemplaza totalmente a la anterior) |
| Resource owner | Propietario de recursos (Resource owner) (el usuario final) |
| Resource Server | Servidor de recursos (Resource Server) (donde están los datos protegidos) |
| Third-party app | aplicación de terceros (third-party application) |
