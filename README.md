<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="Ziyad Tber, Marrakech. Editorial masthead with my pixel-art portrait.">
</picture>

# Ziyad Tber

**Full-Stack & AI Automation Engineer · Marrakech, Morocco**

I like projects that ask me to learn several things at once. Mathematics and physics first gave me a taste for working through difficult questions. Software gave me a way to put an answer in someone’s hands.

Lately I’ve been thinking about a deceptively simple question: when someone sends a business a WhatsApp message, how does the agent answering it know whose records it can read?

## Selected work

### WhatsApp AI Automation Platform

*Independent project · In active development*

I’m building a platform where businesses maintain their own records, an AI agent can answer customer questions from those records, and staff can take over a conversation.

![Message intake passes through a webhook and connection lookup before the agent can use tools within one business.](assets/automation.svg)

Many businesses share one Mastra agent. The interesting decision was **where to establish identity**. My application verifies the incoming webhook signature and looks up the WhatsApp connection. That gives it the business context before the agent sees the message. The tools carry that context into PostgreSQL queries, so a customer asking for a price gets an answer grounded in the right catalog.

[Explore the source](https://github.com/ziyad455/whatsapp-automation) · [Read the tenant isolation design](https://github.com/ziyad455/whatsapp-automation/blob/main/docs/architecture/multi-tenancy.md)

### Tamazight MultiLingo

*Team project · Final phase of the Google DeepMind Gemma 3n Impact Challenge*

![Tamazight written in Tifinagh, ⵜⴰⵎⴰⵣⵉⵖⵜ, and in Latin script.](assets/tamazight.svg)

After the 2023 earthquake in Morocco, language barriers made it harder for rescue workers and Tamazight speakers to communicate. Our team explored what a translation app could offer someone holding a phone with little or no connectivity.

I researched AI approaches and contributed to the application. Working alongside an experienced AI engineer gave me hands-on exposure to model fine-tuning and a closer look at what it takes to bring translation onto a phone.

[Explore the team’s app](https://github.com/mindful-ai-dude/v3.6-Tamazight_MultiLingo_App) · [Team models and datasets](https://huggingface.co/tamazightdev)

## Engineering practice

![Four connected areas of my practice: interfaces, services, relational data, and automation.](assets/practice.svg)

I work primarily in **TypeScript and JavaScript**, building interfaces in **React**, services in **Node.js**, and data models in **PostgreSQL**. My independent work brings those layers together with **AI agents and workflow automation**.

At **King Call**, I work as a full-stack developer across web and mobile applications. At **INVENEO**, I contributed to **Nexus Inclusion**, working on accessible interfaces, performance, technical SEO, and the connection between Astro and Strapi. Earlier automation work involved connecting APIs to reduce repetitive internal tasks.

## A few other things I’ve done

I taught JavaScript at a **CGI–ENSA Marrakech** bootcamp, helping students work through the DOM and debug their own programs. I also won a **Python Data Structures competition** and published **DiffShow**, an open-source CLI that turns Git changes into a review report you can open offline. [DiffShow on npm](https://www.npmjs.com/package/diffshow)

♞ Away from the keyboard, there’s chess, literature, and philosophy. I enjoy the chance to spend time with a difficult position or an unfamiliar point of view.

[Portfolio](https://ziyadprotfilo.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/ziyad-tber/) · [Email me](mailto:tberziad016@gmail.com)
