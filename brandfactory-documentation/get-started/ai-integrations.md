---
title: "AI Integrations"
source: https://brandfactory.telefonica.com/d/iSp7b1DkYygv/n-a#/get-started/ai-integrations
---

# AI Integrations

Tools, workflows and resources to bring AI into your Mística workflow and help you build better products, more efficiently.

#### Available tools

[Embedded content](https://mistica-web.vercel.app/playroom-desktop/preview/#?code=N4Igxg9gJgpiBcIA8AFATjAbgSxgdwBUIIAbAZwAIALbWCgMwjTBgBEYyBrAFwgAcKAegB8AHQB2SKNkwUy3AJ4kYAXmDAKeWtyrwKAdgCcABgA0FCJhhp6JCHj2iQNKLHFOKAX09jxFCkgAwgCGaBAArmQwJBL+-lo6AELhJMrcZLFx2NwwALZkKNYowQDmquoUuRAARtjKegDMXp6Z-tl5ZGoA2q1xSKzB3MEhaFC9cRTc2coqTgCyALfy2GDBFADKq-SMJGMg43GwZGBo2HxTEOKzIOgQvIp8MJrZVBQYwSQUi8urFJC5fEuMHE6Qo2D8ADFsCVcms5sFODAnAd-MEyFFuGoUX0AJKwsrYiY1ABWMDA3ChmKc9DqMX2fgmjP8VBg0KomOAABZjC0GUyJlooDo1NzefzGWRmNd2dw+GR4IJBHhlQA6OwlO4KR5kFWwTCCGkw4LIvn8kTYsX86rhbi8cQAGXBnCxpqZSGStsujvEnEJcTIsNSfv84nwBGC1TU3DQ4RglvFzIw9GltrlCqVqsNsJV-wNdQ4ggAjIWAEwAVn0DU5+mMDULDWMxgAbCXDGWy4IMGQIswC+CcmhxB8APz0cK0FT6asADkLZYaC6nRjLTc5nLLJoTFF8W-86yGaG4FEi4JKfqQgg9du9nB3-PjcREpgO-UGw1CY1dcSm3BmTihRpfIEKCbvyRwnGcFxXPMSxTL82CUP8fBpNECh-BAAKDNg1TKJMEDHlEFAKD2FAAII4nhpB4RQ1p1FAFAAKoUfQYS5BQAGwtRgTQEi9LimiGIuluSB4qUSJfkyJJkhS2TXDSQZ8buLJshyorBs8QpUCKPLqZKYAprK8qKsqeBqhAGoPBwupYIIuRgHwoHiuaEleNi1qeg6TpCQm7o2teTq6YGMQuRMoaEBGUYxnG6lUEmBlpsZmbQtmuYcAAtAWdl8GlqxDOqgiOfyd5bhxcLAX8b7quel5+V6TrFYyD7+E+L4DEMIyfuKP5-iA6ycLSGSKUy4GnOc2CXNcACiACO44CMR4RoGRFEJK83xwcEADkiGXDkAAeR6MEtwRgGAi2DDA5h8GEUDhOS43iGl7xQGhkCwCqhUTAJMAcue2C5GeIVxIKwpcjpQP+Hp8VGYIYBQOIKpUOEZQrJcOq5qj4hkIIZB8KEnDKGQaXyGEiJPRE4iwFAKpkJgZ5DWaDUTE1cTuf5PreeKvkeTegUfMFu4UGF4aRsA0axizTKxTAyZODKCWCCULzhNUOYYYIBDRDLlwrMEtkIRtaV4DA1TDkMkbPbkMBpZYaXyTAADEwTYGlaWpLkaX9jAJRoFhlyfYyTP8jiWN5Z8626xs-WpBkQMXledU+kH-gsy1poALqWs5F7SJgvggKYIA6HkcCIJryiMOIusgJ4QA)

## Mística Scaffold

Create prototypes using Mística components and Figma Make

**Mística Scaffold** is a pre-configured template for Figma Make that bundles the entire Mística design system. It enables designers and product managers to quickly build prototypes aligned with Telefónica's standards, featuring production-ready components, layouts, and design tokens out of the box.

#### Key benefits

- **Design consistency**\
  All components follow Telefónica's brand guidelines and accessibility standards.
- **Fast prototyping**\
  Pre-built components let you focus on functionality rather than styling.
- **Production ready**\
  Generate React code ready to use in real applications from the first prototype.
- **Accessibility first**\
  WCAG 2.0 compliant components with built-in a11y features.

#### Workflow

1. **Find Mística Scaffold**\
   Open Figma Make and look for Mística under Start from an example in the Telefónica organization.
2. **Start with the Scaffold**\
   The scaffold includes theme setup, component library and example pages to get started quickly.
3. **Import Figma Frames** *(optional)*\
   Import your Figma designs directly into Figma Make to use as reference.
4. **Use AI to Build**\
   Describe your UI in natural language using Mística component names. The AI builds with the correct components.
5. **Refine & Export**\
   Fine-tune the prototype and export production-ready React code.

#### Best practices for AI prompts

- **Be specific with component names**\
  Instead of "add a card", write `add a DataCard` or `add a MediaCard`. Exact names ensure the AI uses the correct component.
- **Reference layout patterns**\
  Mention layout components explicitly: `wrap this in a ResponsiveLayout`, `use Stack with 24px spacing`, `organize in a Grid with 2 columns`.
- **Specify variants and props**\
  Include variant information: `create a ButtonPrimary with small size`, `add a DataCard with brand variant`, `use Title1 for the heading`.

## Figma MCP

Model Context Protocol: your AI assistant connected in real time with Figma

**Figma MCP** is a separate workflow that enables AI assistants to directly access design context from your Figma files. Mística is natively synchronized to work seamlessly with Figma MCP, so any design that leverages Mística components translates directly into production-ready code, faster and with less development effort.

#### Key benefits

- **Real-time design sync:** The AI always works with the latest changes from your Figma file, no manual updates needed.
- **Component awareness:** Understands your Mística components and how they are being used in real designs.
- **Token intelligence:** Automatic access to design tokens, colors and spacing directly from Figma.
- **Consistency enforcement:** Generated code matches your actual design files, reducing inconsistencies.

#### What you can do with Figma MCP

- **For designers**: Extract design tokens, component structure, and layout information directly from your Figma files to power AI workflows.
- **For developers**: Generate accurate Mística code based on real designs, reducing manual implementation work and minimizing inconsistencies.

#### Tips for better results

How to structure your Figma files so the agent understands them better

- **Use auto layout** in your frames so the agent can replicate your structure faithfully.
- **Name your layers clearly**, descriptive layer names help the AI understand the hierarchy and intent of each element.
- **Leverage Mística components** from the kit instead of custom elements whenever possible.

Learn more about [Figma MCP.](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)

## Skills

Structured Mística context for front-end developers and their AI assistants

Skills provide front-end developers with quick access to Mística component prop information, best practices, and development guidelines.

#### Install mistica-react skill

You can install Mística skill following the instructions included in our mistica-web repository:

[Install AI / LLM Integration](https://github.com/Telefonica/mistica-web?tab=readme-ov-file#ai--llm-integration)

#### Skill contents

The skill provides your AI assistant the following context:

- **Token usage**\
  How to correctly use Mística design tokens: colors, spacing, borders and shadows.
- **Typography**\
  Type scale, text components and when to use each variant.
- **Icons**\
  Available icon catalog and correct usage with Mística's Icon component.
- **Layout**\
  Layout components (Stack, Grid, ResponsiveLayout) and recommended composition patterns.
- **Theme variants**\
  How to apply and switch between themes for Telefónica's different brands.

#### Questions or feedback?

Reach out via [Teams](https://teams.microsoft.com/l/team/19%3ad2e3607a32ec411b8bf492f43cd0fe0c%40thread.tacv2/conversations?groupId=e265fe99-929f-45d1-8154-699649674a40&tenantId=9744600e-3e04-492e-baa1-25ec245c6f10) if you have questions, find something missing, or want to share how you're using AI with Mística. We're always looking to improve.

This is just the beginning. We're actively working to make AI a real accelerator across all Mística workflows. New integrations, Skills improvements and more tools are on the way.
