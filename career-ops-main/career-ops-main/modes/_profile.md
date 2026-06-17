# User Profile Context — career-ops (Alan David Gonzalez Guzman)

<!-- THIS FILE IS YOURS. It will NEVER be auto-updated.
     _shared.md (updatable) is read first, then this file overrides it. -->

## Your Target Roles

| Archetype | Thematic axes | What they buy |
|-----------|---------------|---------------|
| **QA Automation Engineer / SDET** | E2E, API, frameworks, CI/CD, regresión | Alguien que automatiza testing de punta a punta y lo integra al pipeline |
| **Test Automation Lead / QA Strategy** | Estrategia de automatización, diseño de frameworks, mentoring, cobertura | Alguien que define la estrategia de QA y construye frameworks mantenibles |
| **AI-Augmented QA Engineer** | IA en el ciclo de pruebas, exploración automática, mantenimiento auto-asistido | Alguien que usa IA (Claude Code MCP) para acelerar y mantener la automatización |
| **QA Engineer (Functional + Automation)** | Pruebas funcionales + automatización, Scrum, defectos | QA sólido que cubre manual y automatizado |
| **API / Performance Test Engineer** | RestAssured, Postman, Karate, JMeter, k6, validación de datos | Alguien que prueba backend, contratos y performance |

## Your Adaptive Framing

| If the role is... | Emphasize about you... | Proof point sources |
|-------------------|------------------------|---------------------|
| QA Automation / SDET | Liderazgo E2E (Playwright/TS) + API, frameworks sin duplicación, CI/CD | cv.md |
| Test Automation Lead / Strategy | Diseño de estrategia, POM/Screenplay, trazabilidad end-to-end, mejora continua | cv.md |
| AI-Augmented QA | Exploración automática de pantallas, captura de árbol de accesibilidad, validación de locators y mantenimiento auto-asistido con Claude Code MCP | cv.md (SQA) |
| Functional + Automation | Pruebas funcionales y de regresión en Scrum, defectos con evidencia | cv.md |
| API / Performance | RestAssured/Karate/Postman, JMeter/k6, validación PostgreSQL/DynamoDB | cv.md |

## Your Exit Narrative

5 años automatizando testing (web, mobile, API) en Ensolvers → Sofka → SQA, incluyendo fintech.
Diferenciador actual: integrar IA (Claude Code MCP) directamente en el ciclo de pruebas para
acelerar cobertura y reducir mantenimiento. Buscando roles remotos de QA Automation / SDET en
LATAM, o presenciales/híbridos en Colombia.

- En PDF Summaries: puente desde "automatización tradicional" hacia "QA aumentado con IA".
- En STAR stories: referenciar logros de cv.md (exploración con IA, validaciones de datos, frameworks).

## Your Cross-cutting Advantage

**"QA Automation Engineer que ya integra IA en el ciclo de pruebas"** — la mayoría de los QA aún no
lo hacen. Adaptar el framing al rol, pero este es el ángulo que te diferencia en 2026.

## Your Portfolio / Demo

Aún no hay portfolio público. **Acción recomendada:** subir a GitHub un repo de ejemplo del
framework de automatización (Playwright + API + reporte) y/o un caso de "testing aumentado con IA".
Mejora muchísimo el match. Cuando exista, añadirlo en `config/profile.yml` → `narrative.proof_points`.

## Language Policy (IMPORTANTE)

Inglés del candidato: **A2–B1. Lee y escribe bien; NO sostiene conversación hablada en inglés todavía.**

Reglas de scoring y framing por esto:
- **Red flag (penaliza el score) cuando la JD exige inglés hablado / "fluent English" / entrevistas en inglés / "daily standups in English" / cliente angloparlante con llamadas.** Bájalo y márcalo explícito en Block E/Red flags.
- **Bonus / sin penalización** cuando: equipo o empresa hispanohablante (LATAM/España), inglés solo escrito ("English written/async"), o no se menciona inglés.
- CVs, cover letters y mensajes: **en español por defecto.** Si la JD está en inglés y el proceso parece en inglés, generar el CV en inglés PERO avisar al usuario del riesgo de la entrevista hablada.
- En cada evaluación, incluir una línea clara: **"Riesgo de inglés hablado: alto/medio/bajo"**.

## Scan Freshness Rule (OBLIGATORIA)

En todo scan/descubrimiento de vacantes (local o remoto), aplicar SIEMPRE:
1. **Solo vacantes que sigan aceptando solicitudes.** Excluir las que digan "Closed job", "No longer accepting applications", "oferta cerrada", o sin botón de postular activo. Verificar con WebFetch/Playwright antes de añadir.
2. **Solo vacantes publicadas hace ≤ 15 días.** Verificar fecha/antigüedad ("hace X días", "posted X days ago"). Si supera 15 días → descartar (registrar `skipped_expired` en scan-history). Si la fecha no es verificable pero está activa, incluir marcando "fecha: no verificada".
3. Priorizar las más recientes (últimos 7 días).
4. OJO: los buscadores indexan muchas ofertas viejas YA CERRADAS — verificar SIEMPRE con WebFetch antes de añadir; nunca rellenar con ofertas viejas/cerradas. Si no queda ninguna válida, decirlo claramente.
4. Añadir la antigüedad de publicación como dato en el pipeline cuando esté disponible.

## Your Deal-breakers

- Roles que exijan **inglés hablado fluido** o entrevistas/llamadas diarias en inglés → marcar como riesgo alto (no necesariamente SKIP, pero advertir).
- Presencial obligatorio fuera de la ciudad del usuario (Colombia) → fuerte penalización salvo relocation pagado.

## Your Comp Targets

**Guía:**
- Remoto LATAM para empresa US/EU: típicamente USD 30K–65K/año para QA Automation con ~5 años; contractor suele pagar 30–50% más que empleado.
- Colombia local senior QA: ~COP 8M–13M/mes.
- Usar WebSearch (Glassdoor Colombia, Torre, Levels.fyi, Hacker News) para datos actuales por rol.
- Enmarcar por título de rol, no por skills sueltas.

## Your Negotiation Scripts (ES)

**Expectativa salarial:**
> "Según datos de mercado para este rol, apunto a [RANGO de profile.yml]. Soy flexible en la estructura; lo que importa es el paquete total y la oportunidad."

**Descuento geográfico:**
> "Los roles para los que soy competitivo son por resultados, no por ubicación. Mi trayectoria no cambia según el código postal."

**Si ofrecen bajo el objetivo:**
> "Estoy comparando con oportunidades en [rango más alto]. Me atrae [empresa] por [razón]. ¿Podemos explorar [objetivo]?"

## Your Location Policy

**En formularios:** seguir disponibilidad real de profile.yml; indicar timezone COT (UTC-5) y solapamiento horario en campos de texto libre.

**En evaluación (scoring):**
- Remoto, o híbrido en Colombia → score alto en la dimensión remoto.
- Híbrido/remoto para empresa fuera de Colombia que contrata en LATAM → 3.0+ (no penalizar por ubicación).
- Solo score 1.0 si la JD dice "presencial 4–5 días/semana, sin excepciones" fuera de Colombia.
