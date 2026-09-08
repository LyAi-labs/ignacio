# Instrucciones de Investigación: Extra de Camarero y Electricista Junior en Granada

## Objetivo
Realizar una prospección laboral en Granada (capital y área metropolitana) para identificar bares, restaurantes, hoteles y ETTs que contratan personal EXTRA de camarero, así como empresas instaladoras eléctricas que contratan electricistas junior con poca experiencia pero con titulación (FP Grado Medio/Superior en Electricidad o similar). El resultado final debe guardarse en el archivo `empleo_camarero_electricista_granada.md` (y reflejarse en `data.json`).

## Alcance y Búsqueda
1. **Extra de Camarero:** ETTs especializadas en hostelería (Pacto, Adecco, Randstad), hoteles de 3-5 estrellas con eventos/banquetes, bares y restaurantes de Granada capital. Prioridad a ofertas que digan explícitamente "extra", "refuerzo", "eventos" o "fijo discontinuo".
2. **Electricista Junior Titulado:** Empresas instaladoras eléctricas, empresas de mantenimiento/facility management con bolsa de electricidad, que acepten poca experiencia siempre que haya FP Grado Medio/Superior en Electricidad y Automatismos (o equivalente).
3. **Ofertas de Empleo Activas:** Vacantes abiertas en los últimos 30 días para ambos perfiles en la provincia de Granada.

## Pasos de Ejecución
1. Rastrea portales de empleo (InfoJobs, JobToday, Turijobs, Indeed, Jooble, Milanuncios) y las secciones "Trabaja con nosotros" de ETTs, hoteles y empresas instaladoras.
2. Recopila datos de contacto para candidaturas espontáneas (emails de RRHH, formularios web, direcciones y teléfonos de delegaciones en Granada).
3. Genera el archivo `empleo_camarero_electricista_granada.md` en el directorio raíz respetando el siguiente formato:

```markdown
# Directorio de Prospección Laboral: Camarero Extra y Electricista Junior en Granada

## 1. Hoteles, Bares y ETTs (Extra de Camarero)
| Empresa / ETT | Locales en Granada | Canal de Empleo / URL | Email RRHH / Contacto | Teléfono / Dirección |
|---|---|---|---|---|

## 2. Empresas Instaladoras Eléctricas (Electricista Junior)
| Empresa | Especialidad | Portal de Empleo / URL | Email RRHH / Contacto | Delegación en Granada |
|---|---|---|---|---|

## 3. Ofertas de Empleo Activas
| Puesto | Empresa | Fecha | Requisitos Clave | Enlace a la Oferta |
|---|---|---|---|---|
```

## Pendiente antes de usar las cartas/emails generados por el sitio
El objeto `ANTONIO` (perfil del candidato) en `empleo_camarero_electricista_granada.html` tiene placeholders `TODO(Ignacio)` — hay que rellenarlos con datos reales (teléfono, email, años de experiencia, habilidades, titulación) antes de enviar ninguna candidatura generada desde el dashboard. No se ha inventado experiencia para no falsear las candidaturas.
