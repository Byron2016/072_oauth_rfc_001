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

informative:

--- abstract

El marco de trabajo (framework) de autorización OAuth 2.0 permite que una aplicación de terceros (third-party application) obtenga acceso limitado a un servicio HTTP, ya sea en nombre de un propietario de recursos (Resource owner) a través de la orquestación de una interacción de aprobación entre dicho propietario de recursos (Resource owner) y el servicio HTTP, o permitiendo que la aplicación de terceros (third-party application) obtenga acceso en su propio nombre. Esta especificación reemplaza y deja obsoleto el protocolo OAuth 1.0 descrito en el RFC 5849.

--- middle

# Introducción

El flujo de protocolo abstracto de OAuth 2.0 se describe a continuación:

~~~~~~~~~~~
CLIENT                                                     SERVER
  |                                                            |
  | CON [MID=1234], GET, /status                       ------> |
  |                                                            |
  | <------   ACK [MID=1234], 2.05 Content, 2/0/1/128          |
  |                                                            |
  | CON [MID=1235], GET, /status, 2/1/0/128            ------> |
  |                                                            |
  | <------   ACK [MID=1235], 2.05 Content, 2/1/1/128          |
  |                                                            |
  | CON [MID=1236], GET, /status, 2/2/0/128            ------> |
  |                                                            |
  | <------   ACK [MID=1236], 2.05 Content, 2/2/0/128          |
~~~~~~~~~~~
{: #simple-get title="Simple blockwise GET"}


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
{: #simples-get title="Simple blockwise GET"}
