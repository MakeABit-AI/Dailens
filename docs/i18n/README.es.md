# Dailens

[简体中文](../../README.md) · [繁體中文](README.zh-TW.md) · [English](README.en.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md)

**Escribe tu diario, guarda ideas y organiza el día de mañana en ChatGPT o WorkBuddy.** Dailens vincula cada idea que extraes del diario con la entrada original. Semanas después, puedes volver a leer tus propias palabras y ver qué fue de aquella idea.

[Descargar para ChatGPT](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-ChatGPT.zip) · [Descargar para WorkBuddy](https://raw.githubusercontent.com/MakeABit-AI/Dailens/main/Dailens-1.2.1-WorkBuddy.zip) · **v1.2.1** · Gratis para uso personal no comercial

## Empieza con una entrada de diario

> Anota esto en mi diario y guarda también la última frase como idea.
>
> Hoy me senté un rato junto a la ventana a escuchar la lluvia y me sentí más en calma. Quiero grabar el sonido de la lluvia para escucharlo mientras escribo.

Dailens guarda el texto completo en tu diario y la última frase como una idea aparte, con una referencia a la entrada original. Después puedes retomar el hilo cuando quieras.

| Si quieres… | Prueba a decir… |
| --- | --- |
| Volver al origen de una idea | ¿Qué escribí en mi diario el día que se me ocurrió grabar la lluvia? |
| Dar el primer paso | Convierte la idea de grabar la lluvia en un pequeño proyecto. Este fin de semana quiero empezar grabando un minuto. |
| Ajustar tu agenda | Anoche dormí mal. Reorganiza mi día e indica a qué hora empieza y termina cada tarea. |
| Repasar la semana | ¿Qué conseguí esta semana? ¿Qué me ayudó a recuperar energía? |
| Hacer un balance personal del mes | ¿Cuánto avancé hacia mis metas este mes? ¿Qué momentos me hicieron feliz? |

Puedes editar el balance del día y el plan antes de guardarlos. Responde `确认` («Confirmo») solo si estás de acuerdo con la vista previa actual. Para pausar el registro de ingresos y gastos, escribe `先不记收支`.

## Elige una versión

| | ChatGPT | WorkBuddy |
| --- | --- | --- |
| Ideal para | Consultar y actualizar los mismos datos desde el teléfono y la computadora | Trabajar principalmente en tu propia computadora |
| Requisitos | ChatGPT o Codex con permiso para crear sitios en Sites y plugins personales | WorkBuddy de escritorio, [Node.js](https://nodejs.org/) 24.14 o posterior y permiso para ejecutar scripts locales |
| Almacenamiento | Base de datos de un sitio privado en tu cuenta | Archivo `.dailens/vault.sqlite` en tu carpeta de usuario, sin cifrar |
| Guía incluida | `INSTALL.md` | `dailens/README.md` |

Descarga solo el ZIP de la versión que elijas. Cada versión tiene su propia base de datos. Las guías incluidas están principalmente en chino simplificado. Las fechas se calculan según la hora de Pekín (UTC+8).

### Instalación en ChatGPT

Adjunta el ZIP en ChatGPT o Codex con los permisos indicados. Si no se puede leer el ZIP, descomprímelo y abre la carpeta en Codex. Copia y envía este mensaje.

```text
Revisa el paquete de Dailens y sigue INSTALL.md para crear en mi cuenta un sitio privado al que solo yo tenga acceso y una base de datos vacía. No modifiques mis aplicaciones actuales. Comprueba la conexión después de instalar el plugin, pero aún no inicies la configuración de mis datos.
```

Revisa los permisos de acceso al sitio y sigue las indicaciones para conectar el plugin. Abre una conversación nueva y selecciona el Dailens que acabas de instalar. Para acceder a los mismos datos en el teléfono y en la computadora, usa la misma cuenta y el mismo plugin en ambos dispositivos.

### Instalación en WorkBuddy

Instala Node.js y reinicia WorkBuddy. En «Habilidades → Añadir habilidad → Subir habilidad», selecciona el ZIP y activa Dailens. Si la interfaz solo admite carpetas, descomprime el ZIP y elige la carpeta `dailens` que contiene directamente el archivo `SKILL.md`. Crea una tarea nueva y selecciona Dailens.

```text
Comprueba la instalación de Dailens y dime cuántas herramientas están disponibles. Aún no inicies la configuración de mis datos.
```

Deberían aparecer **35 herramientas**. Si los scripts no se ejecutan, consulta la guía incluida para revisar el conector MCP local. Esta versión se ejecuta en tu computadora. Si está apagada, el teléfono no puede acceder a la base de datos local.

### Primeros pasos

Pregunta «¿Ya está configurada mi base de datos? Solo comprueba el estado». Si es tu nueva base de datos y está vacía, di «Guíame paso a paso para configurarla desde cero». Si ya tienes registros, di «Sigamos donde lo dejamos». Para probarlo, escribe una entrada con tus propias palabras y pregunta en otra conversación «Muéstrame el texto original de la entrada que acabo de guardar».

## Privacidad y copias de seguridad

- La plataforma de IA que elijas procesa la conversación y los datos pertinentes que devuelven las herramientas. Protege tus dispositivos y tu cuenta.
- Para pasar una copia de seguridad del teléfono a la computadora o viceversa, sigue la guía `SYNC.md` del paquete. Exporta una copia manualmente, cífrala y súbela a un **repositorio privado de GitHub o Gitee** que controles. La versión 1.2.1 no ofrece sincronización bidireccional automática ni restauración con un clic. Conserva la base de datos original después de descargar la copia.
- Al [informar de un problema](https://github.com/MakeABit-AI/Dailens/issues/new), indica la plataforma, la versión, los pasos para reproducirlo y el resultado esperado. Los informes son públicos. No incluyas entradas de tu diario, copias de seguridad, claves ni datos de contacto personales.

## Licencia

El uso personal no comercial es gratuito. El uso comercial requiere una licencia de pago por escrito antes de empezar. Al [solicitar una licencia comercial](https://github.com/MakeABit-AI/Dailens/issues/new?title=%E5%95%86%E4%B8%9A%E6%8E%88%E6%9D%83%E7%94%B3%E8%AF%B7), describe brevemente el uso previsto y el número estimado de usuarios. El precio y el contrato se acuerdan en privado. Consulta las condiciones completas en `LICENSE.txt` y `NOTICE.md` dentro del paquete. Para recomendar Dailens, comparte el [enlace al proyecto](https://github.com/MakeABit-AI/Dailens).
