# NAMP

**Gestor de bases de datos para Windows: MySQL, MariaDB, SQL Server y Oracle**, hecho desde cero. Rápido, en español (también en inglés) y pensado para el trabajo diario con bases de producción.

![Inicio de NAMP con MariaDB, SQL Server y Oracle](capturas/inicio.png)

<p align="center">
  <a href="https://github.com/AurioWch/Namp-releases/releases/latest/download/NAMP-Setup.exe"><b>⬇ Descargar NAMP-Setup.exe</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AurioWch/Namp-releases/releases">Todas las versiones</a>
</p>

## Motores

| | MySQL / MariaDB | SQL Server | Oracle |
|---|:---:|:---:|:---:|
| Versiones | MySQL 5.7 · 8 · 9 / MariaDB 10 · 11 | 2016 – 2025 | 12c – 26ai |
| Lateral, tablas, editar datos, DDL | ✔ | ✔ | ✔ |
| Editor SQL (autocompletado, varias sentencias, cancelar) | ✔ | ✔ (lotes con `GO`) | ✔ (PL/SQL, `DBMS_OUTPUT`) |
| Exportar e informes | ✔ | ✔ | ✔ |
| Procesos y variables del servidor | ✔ | ✔ | ✔ |
| Diseñador de tablas y constructor visual | ✔ | ✔ | próximamente |
| Respaldos y restauración | ✔ | ✔ (también `.bak`) | próximamente |
| «Explicar» y asesor de índices | ✔ | próximamente | próximamente |

NAMP detecta solo los motores instalados en tu equipo (XAMPP, Laragon, instancias de SQL Server, Oracle Database Free/XE) y te deja crear la conexión con un clic.

![Elegir el tipo de conexión: MySQL, MariaDB, SQL Server u Oracle](capturas/motores.png)

## Qué puede hacer

- **Editor SQL** con autocompletado de tablas y columnas, formato, varias sentencias a la vez, historial y resultados que se pueden editar, graficar y exportar.
- **Tablas como hoja de cálculo**: editar en línea, agregar y duplicar filas, pegar desde Excel. Todo se guarda en una sola transacción.
- **Constructor visual**: arrastras tablas, unes columnas y NAMP escribe el SQL. También dibuja una consulta escrita a mano y, al ejecutar, muestra el recorrido tabla por tabla.
- **Asesor de índices**: «Explicar» dice en simple por qué una consulta es lenta, sugiere el índice exacto que falta y lo crea con un clic, mostrando el antes y el después.
- **Reemplazar una base con un archivo SQL** en un paso (respaldo automático incluido). Si el archivo viene de MySQL 8 y tu servidor es MariaDB, o al revés, **corrige solo lo que no es compatible**, sin tocar los datos.
- **Respaldos**, **informes** en PDF, Excel y HTML (también programados) y exportar a Excel, CSV, JSON o SQL.
- **Diseñador de tablas**, procesos y variables del servidor, y búsqueda de todo con `Ctrl+K`.
- **A tu gusto**: modos claro, oscuro, gris y cristal, **temas Tinta, One Dark y Tinta oscura**, 8 paletas de color, barra compacta y paneles que se deslizan.

### Editor SQL
![Editor SQL con resultados](capturas/consulta.png)

### SQL Server
![Consulta en SQL Server con TOP y resultados](capturas/sqlserver.png)

### Oracle
![SQL y un bloque PL/SQL en el mismo editor de Oracle](capturas/oracle.png)

### Constructor visual
![Constructor visual con tres tablas unidas](capturas/constructor.png)

### Asesor de índices
![Explicar: la consulta lee la tabla entera y NAMP sugiere el índice](capturas/explicar.png)

### Reemplazar con un archivo SQL
![Revisión de compatibilidad de un archivo de MySQL 8 antes de cargarlo en MariaDB](capturas/reemplazar.png)

### Temas
Tres temas con su propio color y resaltado de SQL, además de los modos de siempre. Se eligen en **Configuración › Temas** o en **Ver › Temas**.

**Tinta**: minimalista, blanco y negro.
![Tema Tinta](capturas/tema-tinta.png)

**One Dark**: azul, con la sintaxis en colores.
![Tema One Dark](capturas/tema-onedark.png)

**Tinta oscura**: grises con acento blanco.
![Tema Tinta oscura](capturas/tema-tintaoscura.png)

### Configuración
![Modos, temas y barra de botones](capturas/temas.png)

### Pantalla de carga
<p align="center"><img src="capturas/carga.png" width="480" alt="Pantalla de carga de NAMP"></p>

### Tu perfil y tu actividad
![Perfil local con la actividad de las últimas semanas](capturas/perfil.png)

## Instalar

1. Ejecuta `NAMP-Setup.exe`. Se instala para tu usuario (no pide permisos de administrador) y crea los accesos directos.
2. Si Windows muestra «Windows protegió su PC», pulsa **Más información → Ejecutar de todas formas** (el instalador aún no está firmado con certificado).

## Actualizaciones

NAMP se actualiza solo: al abrirlo busca versiones nuevas, las descarga en segundo plano y te pregunta antes de reiniciar. Si eliges «Más tarde», se instala al cerrar NAMP. También puedes buscar a mano en **Ayuda › Buscar actualizaciones…**

Tus conexiones, consultas y ajustes se guardan en `%APPDATA%\NAMP` y se conservan al actualizar.

## Privacidad

Todo queda en tu equipo. Las contraseñas de las conexiones se guardan cifradas con tu usuario de Windows. NAMP no envía tus datos ni tus consultas a ningún lado; solo consulta GitHub para buscar actualizaciones.

## Requisitos

Windows 10 u 11 (64 bits) y un servidor, local o remoto:

- **MySQL o MariaDB** (XAMPP, Laragon, MySQL Server…).
- **SQL Server** 2016 o más nuevo (también Express y Developer).
- **Oracle** 12c o más nuevo (Database Free, XE, Standard o Enterprise; también en AWS RDS). No hace falta instalar Oracle Instant Client. Por ahora sin conexión cifrada (TCPS), así que Oracle Autonomous Database en la nube aún no.

## Apoyar el proyecto

NAMP es gratis y lo hago en mi tiempo libre. Si te sirve y quieres apoyarlo, puedes invitarme un café ☕ con **Yape** (Perú). Es totalmente voluntario: NAMP funciona completo igual.

<p align="center"><img src="capturas/yape.png" width="260" alt="QR de Yape para donaciones"></p>

También ayuda mucho contar a otros que existe o avisar si algo falla. ¡Gracias!

---

Este repositorio solo contiene los instaladores. Las capturas usan bases de datos de ejemplo.
