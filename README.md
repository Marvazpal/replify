# 🗣️ Replify

Banco de respuestas reales para situaciones reales. Comunidad anónima, bilingüe (EN/ES), votación al estilo Reddit. Listo para Vercel + Supabase — coste total: 0€.

## Estructura

```
replify/
├── index.html           ← Toda la app (frontend completo)
├── supabase-schema.sql  ← Schema de base de datos
├── vercel.json          ← Config de Vercel
└── README.md
```

---

## Publicarlo en vivo (paso a paso)

### Paso 1 — Crear base de datos en Supabase (gratis, sin tarjeta)

1. Ve a https://supabase.com y crea una cuenta gratis
2. Crea un nuevo proyecto (elige región Europe para mejor velocidad desde España)
3. Ve a **SQL Editor** y pega todo el contenido de `supabase-schema.sql`
4. Pulsa **Run** — se crean las tablas automáticamente
5. Ve a **Project Settings → API** y copia:
   - `Project URL` → la necesitarás en el paso 3
   - `anon public key` → la necesitarás en el paso 3

### Paso 2 — Subir a GitHub

1. Crea cuenta en https://github.com si no tienes
2. Nuevo repositorio → sube los 4 archivos

### Paso 3 — Conectar Supabase al frontend

En `index.html`, busca estas dos líneas al inicio del script y reemplaza:

```javascript
const SUPABASE_URL = 'YOUR_SUPABASE_URL';      // ← pega tu Project URL
const SUPABASE_KEY = 'YOUR_SUPABASE_ANON_KEY'; // ← pega tu anon public key
```

> La anon key es pública y segura para poner en el frontend — Supabase la diseñó así.
> Las políticas RLS del schema controlan qué puede hacer cada usuario.

### Paso 4 — Publicar en Vercel (gratis)

1. Ve a https://vercel.com → "Add New Project"
2. Conecta tu repo de GitHub
3. Deploy — en ~1 minuto tienes la web en vivo
4. Vercel te da dominio gratis: `replify.vercel.app`

### Paso 5 — Dominio propio (opcional, ~10€/año)

- En Vercel → Domains → añade `replify.app` o similar
- Necesario para solicitar Google AdSense

---

## Conectar Supabase real (reemplazar datos demo)

La app ahora mismo usa datos de ejemplo locales. Para usar la base de datos real, en `index.html` reemplaza las funciones `renderSituations()`, `submitSituation()`, etc. con llamadas a Supabase usando su SDK:

```html
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
  const { createClient } = supabase;
  const db = createClient(SUPABASE_URL, SUPABASE_KEY);

  // Cargar situaciones
  const { data } = await db
    .from('situations')
    .select('*, replies(*)')
    .eq('lang', lang)
    .order('created_at', { ascending: false });
</script>
```

---

## Monetización con AdSense

La app tiene slots de anuncio ya preparados (comentados en el HTML). Cuando tengas dominio propio:

1. Solicita AdSense en https://adsense.google.com
2. Espera aprobación (1-14 días)
3. Descomenta los bloques `<ins class="adsbygoogle"...>` y rellena tu ID

**Por qué este formato es ideal para AdSense:**
- La gente navega varias páginas por visita (feed → detalle → otra situación)
- Contenido evergreen — una situación publicada hoy genera tráfico meses después
- SEO natural — los títulos de situaciones son exactamente lo que la gente busca en Google

---

## Estimación de ingresos

| Visitas/día | AdSense estimado/mes | Coste Supabase |
|-------------|----------------------|----------------|
| 500         | 15-30€               | 0€ (gratis)    |
| 2.000       | 60-120€              | 0€ (gratis)    |
| 10.000      | 300-600€             | 0€ (gratis)    |
| 50.000+     | 1.500€+              | ~25€/mes       |

Supabase gratis aguanta hasta 500MB de datos y 2GB de transferencia al mes.

---

## Ideas para crecer

1. **TikTok**: graba pantallas de situaciones polémicas y sus respuestas
2. **Instagram Stories**: "¿Qué harías tú?" con la situación → swipe up a Replify
3. **SEO**: cada situación es una página indexable ("cómo responder a mi jefe cuando...")
4. **Reddit**: comparte situaciones en r/Spain, r/AskReddit, r/Advice con el link
5. **Newsletter**: "Las 5 situaciones más votadas de la semana" — tráfico recurrente garantizado
