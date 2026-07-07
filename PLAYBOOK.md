# Playbook — Career Coach Kit

> ES: Cómo trabajar día a día con el kit una vez instalado. · EN: How to work with the kit day to day once installed.

---

## 🇪🇸 Español

### El método (loop de trabajo)
El kit configura a Claude para trabajar así, en TODA tarea:
1. **Aclara** solo si algo es genuinamente ambiguo (máximo 1 pregunta).
2. **Diagnostica primero:** auditoría + hallazgos + puntaje. **No reescribe todavía.**
3. **Espera tu aprobación.**
4. **Ejecuta** el activo optimizado (CV, About, headline, etc.).
5. **Verifica** contra las reglas y te lista qué datos reales tenés que completar y qué riesgos hay.

### Flujos de trabajo
- **Master CV** → primer paso. Pedile: *"Construí mi master-cv.md a partir de todo lo que hay en materiales/."* Es el inventario acumulativo del que salen todos los CVs.
- **CV** → *"Optimizá mi CV para [rol objetivo], ATS-first, y entregame .docx + PDF."* Diagnóstico → aprobación → ejecución.
- **LinkedIn** → *"Auditá y puntuá mi LinkedIn y sugerí mejoras por sección."* (Ver "Leer LinkedIn" abajo.)
- **GitHub** → *"Revisá mi README de perfil y alinealo con mi CV y LinkedIn."*
- **Búsqueda de empleo** → mantiene `entregables/empleos/ofertas-linkedin.md` con ofertas curadas y a cuáles ya postulaste.
- **Entrevistas / negociación** → *"Preparame para una entrevista de [rol]; simulá preguntas técnicas y de comportamiento."*

### Leer tu LinkedIn de forma confiable
LinkedIn no deja leer bien ciertas secciones (Acerca de, Destacado, Recomendaciones) desde afuera de su UI. Dos caminos **legales y completos** (son TUS datos):
1. **Export de datos (recomendado):** Configuración → Privacidad de los datos → *Obtener una copia de tus datos* → seleccioná todo. Llega un ZIP con CSVs (perfil, puestos, skills, certificaciones, recomendaciones). Lo ponés en `materiales/linkedin/`.
2. **Guardar como PDF:** en tu perfil, botón *Más → Guardar como PDF*. Lo ponés en `materiales/linkedin/`.

Ver `career/materiales/linkedin/LEEME.md` para el paso a paso.

### Público vs privado
Cifras internas del empleador (ej. un ahorro de costos exacto) van **solo al CV**, nunca a LinkedIn/GitHub. En perfiles públicos, la misma idea en cualitativo.

### Qué NO hacer
- No mezclar este espacio con repos de trabajo ni información confidencial.
- No inventar métricas, títulos, herramientas ni experiencia.
- No reclamar seniority/roles no ejercidos formalmente.
- No hacer keyword stuffing ni texto oculto/blanco (los ATS lo rechazan como fraude).

---

## 🇬🇧 English

### The method (working loop)
The kit configures Claude to work like this, on EVERY task:
1. **Clarify** only if genuinely ambiguous (≤1 question).
2. **Diagnose first:** audit + findings + score. **Do not rewrite yet.**
3. **Wait for your approval.**
4. **Execute** the optimized asset (CV, About, headline, etc.).
5. **Verify** against the rules and list what real data you must fill and any risks.

### Workflows
- **Master CV** → the first step. Ask: *"Build my master-cv.md from everything in materiales/."* It's the cumulative inventory every CV is drawn from.
- **CV** → *"Optimize my CV for [target role], ATS-first, and give me .docx + PDF."* Diagnose → approve → execute.
- **LinkedIn** → *"Audit and score my LinkedIn and suggest improvements per section."*
- **GitHub** → *"Review my profile README and align it with my CV and LinkedIn."*
- **Job search** → maintains `entregables/empleos/ofertas-linkedin.md` with curated offers and which ones you applied to.
- **Interviews / negotiation** → *"Prep me for a [role] interview; simulate technical and behavioral questions."*

### Reading your LinkedIn reliably
LinkedIn hides some sections (About, Featured, Recommendations) from outside its UI. Two **legal, complete** paths (it's YOUR data):
1. **Data export (recommended):** Settings → Data privacy → *Get a copy of your data* → select everything. You get a ZIP of CSVs. Put it in `materiales/linkedin/`.
2. **Save to PDF:** on your profile, *More → Save to PDF*. Put it in `materiales/linkedin/`.

See `career/materiales/linkedin/LEEME.md` for the step by step.

### Public vs private
Employer-internal figures (e.g. an exact cost saving) go **only in the CV**, never on LinkedIn/GitHub. On public profiles, keep the same idea qualitative.

### What NOT to do
- Don't mix this space with work repos or confidential information.
- Don't invent metrics, titles, tools or experience.
- Don't claim seniority/roles not formally exercised.
- No keyword stuffing or hidden/white text (ATS auto-reject it as fraud).
