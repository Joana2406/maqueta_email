#  NEXUS Pro X — Documentación de Campaña de Email

---

##  Objetivo de la Campaña

**Tipo:** Lanzamiento de producto + conversión directa
**Producto:** NEXUS Pro X (3 variantes: Lite, Pro, Ultra)
**Audiencia:** Base de suscriptores activos + prospectos calificados (warm leads)
**Canal:** Email Marketing directo
**Duración de oferta:** 48 horas (urgencia real, no artificial)
**Descuento:** 20% exclusivo para lista de email
**Meta principal:** Generar compras directas desde el email
**Meta secundaria:** Tráfico a la página de producto para retargeting

---

##  Anatomía del Email

| Sección           | Propósito                                      |
|-------------------|------------------------------------------------|
| Preheader         | Complementar subject line en el preview        |
| Top bar           | Identidad visual de marca (gradiente)          |
| Header + Nav      | Logo, orientación, confianza                   |
| Hero Banner       | Captar atención, comunicar lanzamiento         |
| Texto promo       | Personalización, beneficios, urgencia          |
| CTA Principal     | Conversión directa                             |
| Cards de producto | Mostrar opciones y precios, decisión de compra |
| Social proof      | Credibilidad con números                       |
| Footer            | Legal, redes, contacto, baja                  |

---

## 🔗 Parámetros UTM usados

```
utm_source=email
utm_medium=[header | nav | cta_principal | product_card | social | footer]
utm_campaign=nexus_launch_2026
utm_content=[btn_hero | card_lite | card_pro | card_ultra | footer_twitter | etc.]
```

> **Tip:** Importar estos parámetros en Google Analytics 4 como campaña.
> Crear un segmento "Email / nexus_launch_2026" para medir conversiones.

---

##  Merge Tags / Personalización

| Tag           | Descripción                                | ESP equivalente           |
|---------------|--------------------------------------------|---------------------------|
| `{{nombre}}`  | Nombre del suscriptor                      | `*|FNAME|*` en Mailchimp  |
| `{{email}}`   | Email para links de baja y preferencias    | `*|EMAIL|*` en Mailchimp  |

---

##  CHECKLIST DE QA — Antes de enviar

###  Contenido
- [ ] El asunto (subject line) tiene menos de 50 caracteres
- [ ] El preheader es diferente al asunto y complementa el mensaje
- [ ] El merge tag `{{nombre}}` está correctamente configurado en el ESP
- [ ] Los precios mostrados son correctos y están vigentes
- [ ] Las fechas de la oferta son correctas (inicio y fin)
- [ ] No hay typos ni errores ortográficos
- [ ] El texto tiene sentido sin imágenes (para clientes con imágenes desactivadas)

###  Imágenes
- [ ] Todas las imágenes tienen atributo `alt` descriptivo
- [ ] Todas las imágenes tienen `width` y `height` definidos
- [ ] Las imágenes están hospedadas en CDN con SSL (https)
- [ ] Las URLs de imágenes son absolutas, no relativas
- [ ] El peso total del email no supera los 100KB (sin imágenes)
- [ ] Las imágenes no contienen texto crítico (puede no cargarse)

###  Links
- [ ] El CTA principal lleva a la URL correcta
- [ ] Todos los links tienen parámetros UTM correctos
- [ ] El link de **Cancelar suscripción** es funcional ← **OBLIGATORIO POR LEY**
- [ ] El link de "Gestionar preferencias" funciona
- [ ] No hay links rotos (usar herramienta de validación)
- [ ] Los links de redes sociales apuntan al perfil correcto

###  Renderizado
- [ ] Probado en **Outlook 2016, 2019, 2021** (usa Word engine)
- [ ] Probado en **Outlook.com** (web)
- [ ] Probado en **Gmail** (web y app móvil)
- [ ] Probado en **Apple Mail** (macOS e iOS)
- [ ] Probado en **Android** (app nativa + Gmail app)
- [ ] El ancho máximo no supera los 600px en desktop
- [ ] Se ve correctamente a 320px de ancho (mobile pequeño)
- [ ] Las imágenes no se rompen en modo oscuro
- [ ] El texto es legible en modo oscuro
- [ ] El botón CTA es visible y clickeable en todos los clientes

###  Legal y Cumplimiento
- [ ] Incluye dirección física de la empresa ← **CAN-SPAM / LFPDPPP**
- [ ] Incluye link de baja (unsubscribe) visible ← **OBLIGATORIO**
- [ ] La lista de envío es de opt-in confirmado (no comprada)
- [ ] El email identifica claramente al remitente
- [ ] El asunto no es engañoso ni clickbait ilegal
- [ ] Se respeta la Ley Federal de Protección de Datos (México)

###  Tracking
- [ ] El pixel de apertura está configurado en el ESP
- [ ] Los UTM están activos en Google Analytics / el panel del ESP
- [ ] Se creó un segmento en GA4 para esta campaña
- [ ] Se definieron métricas de éxito: Open Rate objetivo, CTR objetivo, tasa de conversión objetivo

###  Envío
- [ ] Se realizó un envío de prueba a la lista de testers internos
- [ ] Se aprobó la prueba con el equipo de diseño y marketing
- [ ] El envío está programado en horario de alta apertura (martes-jueves, 10-11am local)
- [ ] Se configuró el seguimiento de rebotes (bounces) y quejas (spam)
- [ ] Está configurado el SPF, DKIM y DMARC del dominio remitente

---

##  KPIs Sugeridos para esta Campaña

| Métrica             | Benchmark industria tech | Meta sugerida |
|---------------------|--------------------------|---------------|
| Open Rate           | 20–25%                   | ≥ 28%         |
| Click-Through Rate  | 2–4%                     | ≥ 5%          |
| Click-to-Open Rate  | 10–15%                   | ≥ 18%         |
| Conversión          | 1–3%                     | ≥ 2.5%        |
| Unsubscribes        | < 0.5%                   | < 0.3%        |
| Spam complaints     | < 0.1%                   | < 0.05%       |

---

##  Herramientas recomendadas para QA

- **Email on Acid** / **Litmus** — previsualizador multi-cliente
- **Mail-tester.com** — puntaje de spam y salud del dominio
- **Putsmail.com** — envío de pruebas rápidas
- **Google Postmaster Tools** — reputación del dominio
- **Really Good Emails** — inspiración y benchmarks

---

*Documentación generada para la campaña `nexus_launch_2026`*
