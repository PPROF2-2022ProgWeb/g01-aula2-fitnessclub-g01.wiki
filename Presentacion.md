### Especificación de Requerimientos de Software

[IEEE_830](https://github.com/PPROF2-2022ProgWeb/g01-aula2-fitnessclub-g01/blob/main/V2/Documentaci%C3%B3n/IEEE_830_Proyecto-FitnessClub.pdf)

### Introducción 
Este documento es una Especificación de Requisitos Software (ERS) para el Sistema de información para la gestión de caja, facturación y	control	de	inventarios. Esta especificación se ha estructurado basándose en las directrices dadas por el estándar IEEE Práctica Recomendada para Especificaciones de Requisitos Software ANSI/IEEE 830, 1998. 

El proyecto presentado al cuerpo docente en el espacio curricular de Practicas Profesionalizantes, el dia () del año 2021, lo cual fue aprobado por el	cuerpo	docente institucional que consiste en un sistema de información para la gestión de caja, facturación y control de inventarios para gestionar las ventas totales, ingresos de proveedores y derivados. 


### Propósito 
El presente documento tiene como propósito definir las especificaciones funcionales, para el desarrollo
de un sistema de información web de un espacio de práctica deportiva, llamada FitnessClub, que además
permitirá reserva de turnos para actividades específicas y la venta online de productos deportivos.

### Alcance
Se identifica los siguientes parámetros de desarrollo:
- Para el dueño del gimnasio: permitir mostrar información de su centro deportivo, ver
turnos reservados y datos de sus clientes.
- Para el usuario final: Obtener información completa y precisa de las actividades y
productos del centro deportivo, además le permitirá registrarse, reservar, modificar o
cancelar los turnos.

### Definiciones, acrónimos y abreviaturas
<html>
<head>
<!--
br
{
mso-data-placement:same-cell;
}
table
{
mso-displayed-decimal-separator:"\.";
mso-displayed-thousand-separator:"\, ";
}
tr
{
mso-height-source:auto;
mso-ruby-visibility:none;
}
td
{
border:.5pt solid windowtext;
}
.NormalTable{cellspacing:0;cellpadding:10;border-collapse:collapse;mso-table-layout-alt:fixed;border:none; mso-border-alt:solid windowtext .75pt;mso-padding-alt:0cm 5.4pt 0cm 5.4pt; mso-border-insideh:.75pt solid windowtext;mso-border-insidev:.75pt solid windowtext}
.fontstyle0
{
	font-family:TimesNewRomanPS-BoldItalicMT;
	font-size:10pt;
	font-style:italic;
	font-weight:bold;
	color:rgb(0,0,0);
}
.fontstyle1
{
	font-size:12pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
.fontstyle2
{
	font-family:TimesNewRomanPS-BoldMT;
	font-size:10pt;
	font-style:normal;
	font-weight:bold;
	color:rgb(0,0,0);
}
.fontstyle3
{
	font-family:TimesNewRomanPSMT;
	font-size:10pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
-->
</head><body>
<!--StartFragment-->


Nombre | Descripción
-- | --
Leader | Persona encargada del diseño de los sistemas y de crear planes que se ajusten con lasnecesidades del proyecto
PM – ProjectManager | Encargada/o de la gestión y organización, tanto logística como técnica del proyecto en cuestion
Usuario | Persona que usará el sistema para gestionar procesos
SIS-I | Sistema de Información Web para la Gestión de ProcesosAdministrativos y Académicos
UI/UX | Interfaz de Usuario / Experiencia de Usuario
ERS | Especificación de Requisitos Software
RF | Requerimiento Funcional
RNF | Requerimiento No Funcional
FTP | Protocolo de Transferencia de Archivos
SRS | Especificaciones de Requisitos de Software
AnalistaFuncional | Encargado/a de verificar el funcionamiento de las aplicaciones teniendo en cuenta lasnecesidades de negocio propuesta
SQL | Lenguaje de consulta Estructurada.
HTML | El Lenguaje de Mercado de Hipertexto (HTML).
CSS | Es lo que se denomina lenguaje de hoja de estilo en cascada y se usa para estilizar elementosescritos en un lenguaje de mercado como HTML
JavaScript | Es el único lenguaje de programación que funciona en los navegadores de forma nativa. Portanto se utiliza como complemento de HTML y CSS para crear paginas Webs.
Angular | Es un framework opensource desarrollado por Google para facilitar la creación y programaciónde aplicaciones web en una sola página, las webs SPA (Single Page Application).
Spring | Spring Booot es un marco web de Jaba basado en microservicios de código abierto que ofreceSpring. Es especialmente útil para los ingenieros de software que desarrollanaplicaciones web y microservicios.
SpringSeciruty | Es una librería de Spring, trata de agrupar toda las funciones de control de acceso de usuario alproyecto Spring.

 
<br style=" font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: normal; orphans: 2; text-align: -webkit-auto; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; ">
<!--EndFragment-->
</body>
</html>

### Referencias
<html>
<head>
<!--
br
{
mso-data-placement:same-cell;
}
table
{
mso-displayed-decimal-separator:"\.";
mso-displayed-thousand-separator:"\, ";
}
tr
{
mso-height-source:auto;
mso-ruby-visibility:none;
}
td
{
border:.5pt solid windowtext;
}
.NormalTable{cellspacing:0;cellpadding:10;border-collapse:collapse;mso-table-layout-alt:fixed;border:none; mso-border-alt:solid windowtext .75pt;mso-padding-alt:0cm 5.4pt 0cm 5.4pt; mso-border-insideh:.75pt solid windowtext;mso-border-insidev:.75pt solid windowtext}
.fontstyle0
{
	font-family:TimesNewRomanPSMT;
	font-size:11pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
.fontstyle1
{
	font-size:12pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
-->
</head><body>
<!--StartFragment-->


Título del Documento | Referencia
-- | --
Standard IEEE 830 -1998 IEEE

 
<br style=" font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: normal; orphans: 2; text-align: -webkit-auto; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; ">
<!--EndFragment-->
</body>
</html>

### DESCRIPCIÓN GENERAL
## Perspectiva del producto
El sistema FitnessClub será un producto diseñado para trabajar en entornos WEB, lo que permitirá su
utilización de forma rápida y eficaz, además proporcionará al cliente el beneficio de llevar a cabo la
coordinación y gestión de los turnos, mientras que al usuario final le facilitara visibilizar los turnos
disponibles, realizar su reserva, modificación y cancelación de los mismos

### Características de los usuarios
<html>
<head>
<!--
br
{
mso-data-placement:same-cell;
}
table
{
mso-displayed-decimal-separator:"\.";
mso-displayed-thousand-separator:"\, ";
}
tr
{
mso-height-source:auto;
mso-ruby-visibility:none;
}
td
{
border:.5pt solid windowtext;
}
.NormalTable{cellspacing:0;cellpadding:10;border-collapse:collapse;mso-table-layout-alt:fixed;border:none; mso-border-alt:solid windowtext .75pt;mso-padding-alt:0cm 5.4pt 0cm 5.4pt; mso-border-insideh:.75pt solid windowtext;mso-border-insidev:.75pt solid windowtext}
.fontstyle0
{
	font-family:TimesNewRomanPS-BoldMT;
	font-size:10pt;
	font-style:normal;
	font-weight:bold;
	color:rgb(0,0,0);
}
.fontstyle1
{
	font-size:12pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
.fontstyle2
{
	font-family:TimesNewRomanPSMT;
	font-size:10pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
.fontstyle3
{
	font-family:SymbolMT;
	font-size:10pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
-->
</head><body>
<!--StartFragment-->


Tipo de usuario | Administrador
-- | --
Formación | Manejo de herramientas informáticas
Actividades | Observa e indaga información de todos sus clientes registrados. Este sistema lepermitirá regular la capacidad de personas que asistan al gimnasio en un mismohorario, para brindar un mejor servicio y disponibilidad de máquinas para serutilizadas.

 
<br style=" font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: normal; orphans: 2; text-align: -webkit-auto; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; ">
<!--EndFragment-->
</body>
</html>
<html>
<head>
<!--
br
{
mso-data-placement:same-cell;
}
table
{
mso-displayed-decimal-separator:"\.";
mso-displayed-thousand-separator:"\, ";
}
tr
{
mso-height-source:auto;
mso-ruby-visibility:none;
}
td
{
border:.5pt solid windowtext;
}
.NormalTable{cellspacing:0;cellpadding:10;border-collapse:collapse;mso-table-layout-alt:fixed;border:none; mso-border-alt:solid windowtext .75pt;mso-padding-alt:0cm 5.4pt 0cm 5.4pt; mso-border-insideh:.75pt solid windowtext;mso-border-insidev:.75pt solid windowtext}
.fontstyle0
{
	font-family:TimesNewRomanPS-BoldMT;
	font-size:10pt;
	font-style:normal;
	font-weight:bold;
	color:rgb(0,0,0);
}
.fontstyle1
{
	font-size:12pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
.fontstyle2
{
	font-family:TimesNewRomanPSMT;
	font-size:10pt;
	font-style:normal;
	font-weight:normal;
	color:rgb(0,0,0);
}
-->
</head><body>
<!--StartFragment-->


Tipo de usuario | Cliente del Gimnasio
-- | --
Formación | Manejo de entornos web
Actividades | Observa información, los turnos disponibles, eligiendo de acuerdo a suconveniencia cuál reservar, y pudiendo también cancelarlos o modificarlos

 
<br style=" font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: normal; orphans: 2; text-align: -webkit-auto; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; ">
<!--EndFragment-->
</body>
</html>

### Restricciones
● El uso del software requiere de conexión a internet.
● Interfaces de usuario Intuitivas.
● Funcional en los navegadores más comunes.
● Debe ser construida como una aplicación cliente-servidor.
● Debe usarse HTML, CSS y Javascript en el front-end.
● Debe usarse Java en el Back-end.
● La comunicación entre cliente y servidor deberá establecerse a través de
protocolos HTTP.
● El aplicativo debe contar con un sistema de validación de sesión.

