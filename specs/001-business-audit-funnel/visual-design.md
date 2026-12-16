# Human × AI visual design directions

**Recommendation** Use the **Systems Blueprint**. Set the homepage in bold Poppins on an off-white surface, then run the Human → Decision → Organization → AI → Outcome sequence across a full-width navy panel. The operating method is the visual signature. Place the approved founder material in About and the dedicated credibility section. Keep the purchase and booking pages focused on the current action.

Compare the three layouts in the [visual direction board](visual-directions.html). The board uses the proposal’s navy, white and gold direction and shows the Poppins heading and body system. Lora is reserved for quotations in the fuller site. The exact colors are proposed. “Organization” is the current diagram label for the study, pending the copy decision in [the decision record](research.md). The existing Sarahegy build is a reference for CRM configuration and workflow reuse.

## Three distinct directions

| Direction | First impression and layout | Best at | Tradeoff |
| --- | --- | --- | --- |
| **Systems Blueprint** | Strong sans-serif headline and a full-width navy process map. The five connected stages run horizontally on desktop and stack below the CTA on mobile. | Explaining what the method does while preserving a direct route to the €500 audit. | Longer labels need generous space and responsive wrapping. |
| **Human / AI Roles** | Two aligned columns show the decisions people own and the work AI supports. Paired rows make the relationship clear without a decorative illustration. | Answering what people and AI each do, an immediate question for a leadership team exploring adoption. | Pairs should remain adjacent when stacked on mobile. The examples need content review before publication. |
| **Decision Brief** | A compact navy masthead opens into a clean brief with the problem, the audit summary, and a visible price and duration. The framework follows below. | Moving offer-aware visitors quickly toward purchase. Its summary pattern also works well on `/audit`. | On the homepage, less screen space is available for context and differentiation before the offer. |

For the recommended route, the first composition was a series of equally weighted cards. The revised composition uses a continuous five-stage diagram. The order is meaningful to the service, so the diagram can explain the framework without asking visitors to scan five separate feature descriptions.

## References by design problem

- **Framework diagrams.** Use a consistent grid, common connector spacing and clear labels for the five-stage relationship. IBM’s guidance is a reference for diagram discipline. [IBM technical diagrams](https://www.ibm.com/design/language/infographics/technical-diagrams/design/)
- **Booking and intake.** Use visible field labels, specific errors beside fields and, when supported, a linked error summary above the form. [GOV.UK error summary](https://design-system.service.gov.uk/components/error-summary/)

## Recommended token foundation

| Primitive | Value | Semantic use |
| --- | --- | --- |
| Navy | `#11253A` | Primary text, diagram surface, dark sections |
| White | `#FFFFFF` | Main reading and form surfaces, inverse text |
| Mist | `#EEF3F5` | Quiet alternate sections and summary surface |
| Slate | `#42566A` | Supporting labels and explanatory copy |
| Gold | `#EBC170` | Primary action surface, with navy text |
| Green | `#285E51` | Success text and small explanatory accents |

Use gold as the warm amber accent for nonessential emphasis. Set semantic status tokens separately as delivery states are configured. Use words and icons for status and error feedback. Use labelled outlines for focus, navy on light surfaces and white on navy. Body copy remains under about 65 characters per line. Measure final rendered states against the [W3C contrast criterion](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html).

| Token | Value or alias | Use |
| --- | --- | --- |
| `--font-quote` | Lora, Georgia, serif | Quotations and long-form founder story accents |
| `--font-ui` | Poppins, Arial, sans-serif | Headlines, body, CTA, forms and navigation |
| `--text-hero` | `clamp(2.25rem, 5vw, 4.5rem)`, 1.08 line height | Hero, Poppins 600 |
| `--text-section` | `clamp(1.75rem, 3vw, 3rem)`, 1.15 line height | Page sections, Poppins 600 |
| `--text-body` | `1rem`, 1.6 line height | Poppins 400 on mobile and desktop |
| `--page-gutter` | `clamp(1rem, 4vw, 4rem)` | Shared section and header edges |
| `--section-space` | `clamp(3rem, 7vw, 7rem)` | Major sections |
| `--action-background` / `--action-text` | `--color-gold` / `--text-primary` | Semantic primary action pair |
| `--button-primary-bg` / `--button-primary-text` | `--action-background` / `--action-text` | Component mapping for every primary button |

Use spacing steps of 4, 8, 16, 24, 32, 48, and 64 px for components. Give the left-aligned headline its own row, then use a smaller supporting-copy and CTA row above the full-width process map. On mobile, order the headline, explanation, CTA, and vertical diagram in a single column. Use the prescribed four-statement intro as the main motion sequence. Keep the diagram readable when animation is off and honor reduced motion.

## GuaranteedCRM components

| Component | Reuse and states |
| --- | --- |
| Header and navigation | Shared layout across marketing pages. Visible focus, touch-friendly menu, and a single audit destination. |
| Primary audit action | One style and one label for entry to `/audit`. On the Audit page, label the external purchase action **Continue to payment** and show **€500** and **2 hours** alongside it. |
| Framework diagram | Ordered HTML list with CSS connectors. Desktop panels and mobile stacking share the same reading order. |
| Founder and proof | Portrait, credential text and attributable proof in editable blocks. Use only approved assets and testimonials. |
| Offer summary | Price, duration, outcomes and the current action. Keep it visible early on mobile. |
| Booking and intake | Native calendar and form where available. Show time zone, clear unavailable states, inline validation, and a next step for paid visitors who need to resume. |
| FAQ and confirmation | Keyboard-operable disclosure for FAQ. Confirmation shows appointment details, preparation, and approved delivery wording. |

Map fonts and color roles to global theme settings where available. Save the shared header/footer, editorial split, proof and offer summary as reusable builder sections. If a CSS snippet is needed for tokens or the diagram, scope it to this funnel before installing it. Initial proof of fit is the Home hero plus the Audit offer summary in the separate CRM preview.
