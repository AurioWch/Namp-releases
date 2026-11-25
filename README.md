# NAMP

**Gestor de bases de datos MySQL y MariaDB para Windows**, hecho desde cero. Rápido, en español (también en inglés) y pensado para el trabajo diario con bases de producción.

![Inicio de NAMP](capturas/inicio.png)

<p align="center">
  <a href="https://github.com/AurioWch/Namp-releases/releases/latest/download/NAMP-Setup.exe"><b>⬇ Descargar NAMP-Setup.exe</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/AurioWch/Namp-releases/releases">Todas las versiones</a>
</p>

## Qué puede hacer

- **Editor SQL** con autocompletado de tablas y columnas, formato, varias sentencias a la vez, historial y resultados que se pueden editar, graficar y exportar.
- **Tablas como hoja de cálculo**: editar en línea, agregar y duplicar filas, pegar desde Excel. Todo se guarda en una sola transacción.
- **Constructor visual**: arrastras tablas, unes columnas y NAMP escribe el SQL. También dibuja una consulta escrita a mano y, al ejecutar, muestra el recorrido tabla por tabla.
- **Asesor de índices**: «Explicar» dice en simple por qué una consulta es lenta, sugiere el índice exacto que falta y lo crea con un clic, mostrando el antes y el después.
- **Reemplazar una base con un archivo SQL** en un paso (respaldo automático incluido). Si el archivo viene de MySQL 8 y tu servidor es MariaDB, o al revés, **corrige solo lo que no es compatible**, sin tocar los datos.
- **Respaldos**, **informes** en PDF, Excel y HTML (también programados) y exportar a Excel, CSV, JSON o SQL.
- **Diseñador de tablas**, procesos y variables del servidor, y búsqueda de todo con `Ctrl+K`.
- **A tu gusto**: modos claro, oscuro, gris y cristal, 8 paletas de color y barra compacta.

### Editor SQL
![Editor SQL con resultados](capturas/consulta.png)

### Constructor visual
![Constructor visual con tres tablas unidas](capturas/constructor.png)

### Asesor de índices
![Explicar: la consulta lee la tabla entera y NAMP sugiere el índice](capturas/explicar.png)

### Reemplazar con un archivo SQL
![Revisión de compatibilidad de un archivo de MySQL 8 antes de cargarlo en MariaDB](capturas/reemplazar.png)

### Configuración
![Idioma, modos y barra de botones](capturas/configuracion.png)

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

Windows 10 u 11 (64 bits) y un servidor MySQL o MariaDB, local (XAMPP, Laragon…) o remoto.

---

Este repositorio solo contiene los instaladores. Las capturas usan una base de datos de ejemplo.
