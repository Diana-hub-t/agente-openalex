# Agente orquestado de consulta científica (OpenAlex)

Prototipo de la actividad práctica del taller «De la IA Generativa a los Agentes Orquestados» (Congreso Conexión IA 2026, UCE).
Replica la arquitectura propuesta en el taller fuera de CEDIA Studio, porque el acceso temporal a la plataforma caducó antes de la entrega.

## Arquitectura

| Componente | Qué hace |
|---|---|
| **Coordinador** | Interpreta la pregunta en español: extrae términos, periodo («recientes», «desde 2022», «entre 2019 y 2023»), país, acceso abierto y orden. Arma el plan y delega. |
| **Agente de búsqueda** | Consulta la API de OpenAlex (`/works`) con búsqueda booleana español/inglés y filtros. Obtiene título, autores, año, fuente, citas y enlace (DOI o ficha OpenAlex), y la distribución por año (`group_by`). |
| **Agente de síntesis** | Redacta un resumen basado en reglas que solo afirma lo que está en los registros recuperados; cada afirmación cita referencias numeradas y enlazadas. |

El panel «Orquestación» muestra en vivo el estado de cada agente y el registro de delegaciones, incluidas las URL reales consultadas (con la clave oculta).

## Uso

1. Abrir la página publicada.
2. (Recomendado) Pegar una clave gratuita de OpenAlex en «Clave de API» (se obtiene en https://openalex.org/settings/api). Se guarda solo en el navegador.
3. Escribir una pregunta o elegir un ejemplo y pulsar **Consultar**.

## Limitaciones

- La síntesis es automática y basada en reglas, no un modelo de lenguaje: resume metadatos, no lee los textos completos.
- La búsqueda de OpenAlex recorre título, resumen y texto completo, así que pueden aparecer trabajos poco pertinentes.
- Sin clave de API, el cupo diario de OpenAlex es muy pequeño.

Datos: OpenAlex (CC0).
